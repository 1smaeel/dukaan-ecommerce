# syntax=docker/dockerfile:1
# Production image for the Spree backend, built from this monorepo's own gems.
#
# The Rails app shell comes from spree/spree-starter (pinned below); the Spree
# engines come from ./spree in this repository via SPREE_PATH, so the deployed
# API is exactly the code in this checkout. API only: the admin dashboard and
# storefront are deployed separately (see deploy/README.md).
#
# Build context: repository root.
#   docker build -f deploy/render/Dockerfile -t dukaan-backend .

ARG RUBY_VERSION=4.0.1

FROM docker.io/library/ruby:$RUBY_VERSION-slim AS base
WORKDIR /rails
RUN apt-get update -qq && \
  apt-get install --no-install-recommends -y curl libjemalloc2 libvips && \
  ln -s /usr/lib/$(uname -m)-linux-gnu/libjemalloc.so.2 /usr/local/lib/libjemalloc.so && \
  rm -rf /var/lib/apt/lists /var/cache/apt/archives
ENV RAILS_ENV="production" \
  BUNDLE_PATH="/usr/local/bundle" \
  BUNDLE_WITHOUT="development:test" \
  SPREE_PATH="/spree" \
  LD_PRELOAD="/usr/local/lib/libjemalloc.so"

FROM base AS build
ARG SPREE_STARTER_REF=489cfcf9bd70e4edb698284e5358487fa50bba34
RUN apt-get update -qq && \
  apt-get install --no-install-recommends -y build-essential git libpq-dev libyaml-dev pkg-config zlib1g-dev && \
  rm -rf /var/lib/apt/lists /var/cache/apt/archives

RUN git init -q /rails && cd /rails && \
  git fetch -q --depth 1 https://github.com/spree/spree-starter.git "$SPREE_STARTER_REF" && \
  git checkout -q FETCH_HEAD && rm -rf .git .env

COPY spree /spree/spree

# Drop add-ons this deployment does not use, to fit a 512 MB instance: the
# dashboard is hosted on Vercel, and EasyPost, Meilisearch, OpenTelemetry,
# extra backend translations and Sentry are not configured.
RUN sed -i -E "/gem '(spree_dashboard|spree_easypost|spree_meilisearch|spree_opentelemetry|spree_i18n|sentry-rails|sentry-ruby)'/d" Gemfile && \
  rm -f config/initializers/sentry.rb

# SOLID_QUEUE_MODE=async runs the job supervisor, workers, dispatcher and
# scheduler as threads inside Puma instead of forked processes — one copy of
# the app in memory instead of five, which is what fits a 512 MB instance.
RUN echo 'solid_queue_mode :async if ENV["SOLID_QUEUE_MODE"] == "async"' >> config/puma.rb

# RAILS_YJIT=false skips the YJIT compiler, which trades memory for speed.
RUN echo 'Rails.application.config.yjit = false if ENV["RAILS_YJIT"] == "false"' > config/initializers/yjit_switch.rb

# RAILS_EAGER_LOAD=false loads application code on first use instead of at
# boot, so code paths nobody calls never take up memory.
RUN sed -i 's/config.eager_load = true/config.eager_load = ENV.fetch("RAILS_EAGER_LOAD", "true") == "true"/' config/environments/production.rb && \
  grep -q 'RAILS_EAGER_LOAD' config/environments/production.rb

# The lockfile pins the released gems; re-resolving against the local engines
# rewrites it with a PATH block, which is why BUNDLE_DEPLOYMENT stays off here.
RUN bundle install && \
  rm -rf ~/.bundle/ "${BUNDLE_PATH}"/ruby/*/cache "${BUNDLE_PATH}"/ruby/*/bundler/gems/*/.git && \
  bundle exec bootsnap precompile --gemfile app/ lib/ && \
  SECRET_KEY_BASE_DUMMY=1 ./bin/rails spree:install:migrations assets:precompile

FROM base
RUN groupadd --system --gid 1000 rails && \
  useradd rails --uid 1000 --gid 1000 --create-home --shell /bin/bash
USER 1000:1000
COPY --chown=rails:rails --from=build "${BUNDLE_PATH}" "${BUNDLE_PATH}"
COPY --chown=rails:rails --from=build /spree /spree
COPY --chown=rails:rails --from=build /rails /rails

# The starter's entrypoint runs db:prepare (create, load schema, seed on a new
# database; migrate an existing one) before the server starts.
ENTRYPOINT ["/rails/bin/docker-entrypoint"]
EXPOSE 3000
CMD ["./bin/rails", "server", "-b", "0.0.0.0"]
