
# SMART Technical Documentation


This is the SMART technical documentation, hosted at
<http://docs.smarthealthit.org>

- See <http://smarthealthit.org> for high-level project info and news
- Need help? Ask a question at <http://groups.google.com/group/smart-on-fhir>
- Found an error in these docs? Fork them on Github and send us a pull
  request!


## Local build

- Install [rbenv](https://github.com/rbenv/rbenv)
- Install ruby 3.4.9 as a venv option: rbenv install 3.4.9
- Clone this repo and get inside it
- Create a venv with rbenv local 3.4.9
- Run `gem install builder`
- Run `builder install` to install dependencies
- Run `bundle exec jekyll serve`
- Open http://localhost:4000 in a browser
