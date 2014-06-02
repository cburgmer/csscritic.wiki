Running from the command line
-----------------------------

Currently in the making is a command-line runner using [PhantomJS](http://phantomjs.org/). While still not fit for a
shared build-pipeline (e.g. no easy way to "fix" builds) the first shot is up and running:

    $ phantomjs dist/csscritic-phantom.js -f example/signedOff.json example/pageUnderTest.html

If the fingerprint of the page under test matches the one given in the `signedOff.json` file then the CLI will generate a reference image. In the future we want to combine both a signing-off process with the image diff approach to share accepted renderings inside a development team.
