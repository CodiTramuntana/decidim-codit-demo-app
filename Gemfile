# frozen_string_literal: true

source "https://rubygems.org"

ruby RUBY_VERSION

DECIDIM_VERSION = { git: "https://github.com/CodiTramuntana/decidim.git", branch: "release/0.31-stable" }.freeze

gem "decidim", DECIDIM_VERSION
gem "decidim-conferences", DECIDIM_VERSION
gem "decidim-demographics", DECIDIM_VERSION
gem "decidim-initiatives", DECIDIM_VERSION
gem "decidim-sortitions", DECIDIM_VERSION

gem "decidim-cdtb", git: "https://github.com/CodiTramuntana/decidim-module-cdtb.git", branch: "main"

gem "decidim-collaborative_texts", DECIDIM_VERSION
gem "decidim-elections", DECIDIM_VERSION
gem "decidim-templates", DECIDIM_VERSION

gem "decidim-challenges", "~> 0.9.0"
gem "decidim-decidim_awesome", "0.14.0"
gem "decidim-file_authorization_handler", git: "https://github.com/coditramuntana/decidim-file_authorization_handler", branch: "main"
gem "decidim-term_customizer", git: "https://github.com/mainio/decidim-module-term_customizer", branch: "release/0.31-stable"

# 7zip problems temporal fix
# https://github.com/masamitsu-murase/seven_zip_ruby/issues/41
gem "seven_zip_ruby", git: "https://github.com/andrewhamon/seven_zip_ruby", branch: "ah/install-so-in-gem-lib"

# TODO: Psych problem: https://github.com/laserlemon/figaro/issues/289
# gem "figaro"
gem "dotenv", "~> 3.2.0"

# required by puma
gem "matrix"

gem "daemons"
gem "delayed_job", "~> 4.1.13"
gem "delayed_job_active_record"

gem "geocoder", ">= 1.6"
gem "openssl"
gem "puma"
gem "whenever"

# concurrent-ruby v1.3.5 has removed the dependency on logger
gem "concurrent-ruby"

gem "ruby-vips", "2.2.1"

group :development, :test do
  gem "better_errors"
  gem "binding_of_caller"
  gem "bootsnap"
  gem "decidim-dev", DECIDIM_VERSION
end

group :development do
  gem "letter_opener_web"

  gem "listen"
  gem "web-console"
end
