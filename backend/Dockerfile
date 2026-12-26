# syntax=docker/dockerfile:1

ARG RUBY_VERSION=4.0.10
FROM ruby:${RUBY_VERSION}-slim@sha256:a8dbaa17068941812c9eeee3cfccf8ee4e46ca862eb70edf12659bc261b49f57 AS base

WORKDIR /app
ENV LANG=C.UTF-8 \
    BUNDLE_JOBS=4 \
    BUNDLE_RETRY=3 \
    BUNDLE_PATH=/usr/local/bundle \
    PATH="/usr/local/bundle/bin:${PATH}"

RUN apt-get update -qq \
    && apt-get install -y --no-install-recommends ca-certificates curl libpq5 libyaml-0-2 \
    && rm -rf /var/lib/apt/lists/*

FROM base AS development
ENV RAILS_ENV=development
RUN apt-get update -qq \
    && apt-get install -y --no-install-recommends build-essential git libpq-dev libyaml-dev \
    && rm -rf /var/lib/apt/lists/*
COPY Gemfile Gemfile.lock ./
RUN bundle install
COPY . .
EXPOSE 3000
CMD ["bin/rails", "server", "-b", "0.0.0.0"]

FROM base AS build
ENV RAILS_ENV=production \
    BUNDLE_WITHOUT="development:test" \
    BUNDLE_DEPLOYMENT=true
RUN apt-get update -qq \
    && apt-get install -y --no-install-recommends build-essential git libpq-dev libyaml-dev \
    && rm -rf /var/lib/apt/lists/*
COPY Gemfile Gemfile.lock ./
RUN bundle install && rm -rf /usr/local/bundle/cache/*.gem
COPY . .

FROM base AS production
ENV RAILS_ENV=production \
    BUNDLE_WITHOUT="development:test"
COPY --from=build /usr/local/bundle /usr/local/bundle
COPY --from=build --chown=1000:1000 /app /app
USER 1000:1000
EXPOSE 3000
CMD ["bin/rails", "server", "-b", "0.0.0.0"]
