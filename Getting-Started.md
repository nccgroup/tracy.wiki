## Extension Setup
Install the browser extension with Firefox or Chrome using one of the following links:

[firefox](https://addons.mozilla.org/en-US/firefox/addon/tracyplugin/)<br>
[chrome](https://chrome.google.com/webstore/detail/tracy/lcgbimfijafcjjijgjoodgpblgmkckhn)

Or use the icon at the bottom, right of the UI. 

### If you running tracy from a release that is not the latest release or from a particular commit

load the extension using the add-on [developer options](https://developer.chrome.com/extensions/getstarted). When
loading an unpacked extension, load the `plugin/manifest.json` file from the commit version you are trying 
to run tracy from. Currently, the extension and binary go hand-in-hand and aren't really worrying about
backwards compatibility until its more stable.

## Running the binary

~~~
$ ./tracy 
Tracer server:	127.0.0.1:7777
~~~

## Setting up the extension

The host and port should match the host and port that is listed in the command line when you run the binary:

* In Firefox, navigate to `about:addons` in the URL bar to configure the preferences to the desired host and port.
* In Chrome, navigate to `chrome://extensions` in the URL bar, click the `Details` button, and then `Extension options` to configure the host and port.

## Usage
The entire workflow for the extension involves inserting "tracer strings" into the
web page being tested. A tracer string is a special string that the `tracy` knows 
about and can look for in HTTP requests, DOM mutations, and other potentially interesting
JavaScript interactions. These tracer strings are created using the `tracy` logo (the owl) next to inputs
that are either replaced by the `tracy` proxy or generated on-the-fly.

While navigating a web application, the extension will highlight potential fields 
of interest with a colored box and the `tracy` logo. The tester can click the logo and pick
from a dropdown of configured tracer strings to fill the input field with. Usually, this will 
look like `zzXSSzz` or `zzPLAINzz`. For a listing of the various tracers and their payloads,
see the configuration section. `tracy` stores these payloads and looks for them in the DOM
while the tester browses the application.

![extension-use](https://user-images.githubusercontent.com/16947503/39001504-469baf0e-43ab-11e8-8643-e1e1751ee6f1.png)

Tracer strings should be chosen wisely, as the server of the web application might 
not accept all types of tracer string payloads as input. For example, email form
fields often have strict input validation and will probably not accept an 
`zzXSSzz` payload. However, it may accept a `zzPLAINzz` tracer string acting
as the alias to a known email address:

~~~
jake.heath+azxdcfasdwrk@example.com
~~~

After a tracer string has been added to an input field, the tester will submit the
form. The `tracy` proxy will find any tracer strings
in the request and replace them with their corresponding tracer string payload. 
Any time these random values are spotted in a potential sink location, an event is 
triggered by the proxy or the extension. These events can be viewed in the UI, default
located at http://127.0.0.1:7777. 

The UI shows all tracer strings that have been added to the web application and
the locations where they have triggered events. Additionally, there is a tracer API
exposed at http://127.0.0.1:7777 that can be used to build more complex UIs or programs
to analyze the sinks and sources of an application after all the data has been collected.
The API documentation can be found [here](https://github.com/nccgroup/tracy/wiki/API)