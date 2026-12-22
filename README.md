# LcSolrSortable

[![Lint and Test](https://github.com/tulibraries/lc_solr_sortable/actions/workflows/lint-test.yml/badge.svg?branch=main)](https://github.com/tulibraries/lc_solr_sortable/actions/workflows/lint-test.yml)
[![Coverage Status](https://coveralls.io/repos/github/tulibraries/lc_solr_sortable/badge.svg?branch=main)](https://coveralls.io/github/tulibraries/lc_solr_sortable?branch=main)

This module provides a method which will convert Library of Congress call numbers into alphabetic strings that can easily sorted by Solr.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'lc_solr_sortable'
```

And then execute:

	$ bundle

Or install it yourself as:

	$ gem install lc_solr_sortable

## Usage

Example:

```ruby
sortable = LcSolrSortable.convert("QA71.5.B5")
```

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and tags, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing
Bug reports and pull requests are welcome on GitHub at https://github.com/tulibraries/lc_solr_sortable. This project is intended to be a safe, welcoming space for collaboration, and contributors are expected to adhere to the [Contributor Covenant](http://contributor-covenant.org) code of conduct.

## License
The gem is available as open source under the terms of the [MIT License](http://opensource.org/licenses/MIT).
