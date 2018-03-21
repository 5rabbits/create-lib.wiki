Running your library tests with `yarn test` will automatically generate multiple coverage reports:

- You will a see a summary at the end of your tests:

  [[images/coverage/coverage-summary.png]]

- A full html report can be accessed opening `tests/coverage/index.html` on your browser.

  [[images/coverage/coverage-html.png]]

- A `lcov` report will be generated and sent to Codecov if you configure it with TravisCI.
