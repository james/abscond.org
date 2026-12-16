source "https://rubygems.org"

gem "jekyll"
# Liquid 4 requires bigdecimal, which Ruby 3.4 no longer includes as a default gem.
gem "bigdecimal"
gem "sass-embedded", ">= 1.109.0"

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-sitemap"
  gem "jekyll-archives"
  gem 'jekyll-compose'
end

# Bundle time zone data for Windows and JRuby.
gem "tzinfo-data", platforms: [:windows, :jruby]

# Performance-booster for watching directories on Windows
gem "wdm", platforms: [:windows]
