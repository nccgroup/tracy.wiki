# Table of Contents
1. [Overview](#overview)
1. [Running it](#for-just-running-it)
1. [Compiling From Source](#for-compiling-it-from-source)
1. [Extension Setup](#extension-setup)
1. [Workflow](#workflow)
1. [Advanced Usage](#advanced-usage)

# Overview
## Thesis Statement
A tool designed to assist with finding all sinks and sources of a web
application and display these results in a digestible manner.

## Why it was written
There are many different ways to trigger XSS, especially considering the large
number of frontend frameworks that have been made popular in the last few years.
For example, some of the less traditional ways of exploiting XSS can be through:
* DOM clobbering<sup>[1](#dom-clobbering)</sup>
* DOM injection<sup>[2](#dom-xss)</sup>
* Frontend template injection<sup>[3](#ftemplate-inj)</sup>
* Backend template injection<sup>[4](#btemplate-ing)</sup>
* Open redirects<sup>[5](#open-redirect)</sup>

These attack vectors are significantly different than traditional stored and
reflected XSS cases and they require new tools for finding them effectively.

Many similar tools only look for server response reflection, however this is not
very helpful if all output encoding is performed by the frontend. In order to
really gain knowledge about all the true sinks of the application, we need a
tool that grants us "X-ray vision into the DOM"<sup>[6](#michael)</sup>.

This extensions was written with the goal of eliminating XSS by
assisting a penetration tester in identifying every source of input into an
application and following that input to all of its sinks. These cases are
documented and stored as references that can be used to identify the locations
of potentially risky input.

<a name="dom-clobbering">1</a>: http://www.thespanner.co.uk/2013/05/16/dom-clobbering/<br>
<a name="dom-xss">2</a>: https://www.owasp.org/index.php/DOM_Based_XSS<br>
<a name="ftemplate-inj">3</a>: http://blog.portswigger.net/2016/01/xss-without-html-client-side-template.html<br>
<a name="btemplate-inj">4</a>: http://blog.portswigger.net/2015/08/server-side-template-injection.html<br>
<a name="open-redirect">5</a>: https://sites.google.com/site/bughunteruniversity/best-reports/openredirectsthatmatter<br>
<a name="michael">6</a>: Michael Roberts<br>

## Sinks vs Sources
Sources include input from:
* Form fields
* Query parameters
* Post body parameters
* Header values

Sinks include output from:
* Server responses 
* DOM writes
* Instances of `eval`
* Instances of `setTimeout`
* Instances of `setInterval`

## How it works
While browsing a web application, a user flags particular input they would like
to be traced. The extension marks this input with a reference and documents any
time this reference is seen in a server response, written to the DOM, or used in
one of the other dangerous method mentioned above. 

The extension makes use of a light-weight proxy to monitor server responses and
MutationObserver<sup>[7](#mutation-obs)</sup> to monitor DOM writes. Additionally,
the extension proxies<sup>[8](#proxy-func)</sup> a few functions that are considered
dangerous and checks to see if these functions are executing arguments that contain
one of the collected references.

<a name="mutation-obs">7</a>: https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver<br>
<a name="proxy-func">8</a>: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy

## What it is not
* It is not a web application scanner or automated tool. It requires human interaction and guidance about what the sources of input are.
* It is not an AI XSS finder.
* It is not a static analyzer.

# For just running it
Download the corresponding release binary from <https://gitlab.na.nccgroup.com/jheath/tracy/tags> and run it:

```bash
# Run the proxy server and the tracer API. Pick the binary that works for your host.
$ ./tracy-linux-amd64
```

# For compiling it from source
## Prerequisites
### SQLite3
The tracer API uses a sqlite3 database. Make sure these dependencies are installed
before running the program. For Windows, follow the instructions here<sup>[9](#windows-install)</sup>.
For Linux and Mac, respectively, use the below commands:
```bash
# Linux
$ sudo apt-get install sqlite3 libsqlite3-dev
```

```bash
# Mac
$ brew install sqlite3
```
<a name="windows-install">9</a>: https://sqlite.org/download.html

## Golang
The tracer API and proxy are written in Golang. Make sure Golang is installed
and the `$GOPATH` environment variable is properly set up.<sup>[11](#golang-install)</sup>
Also, make sure `$GOPATH/bin` is in your path so we can run some commands from the 
command line.

Mac Users: Due to a bug with CGo, make sure you have at least version 1.8.1 of Golang
installed.<sup>[12](#golang-mac-version)</sup>

<a name="golang-install">10</a>: https://golang.org/doc/install<br>
<a name="golang-mac-version">11</a>: https://github.com/golang/go/issues/19734

## Proxy and API Setup
### You can get it
```bash
# Make these directories wherever your Golang sources live on your system.
$ mkdir -p $GOPATH/{src,bin}
# Download the source files into that directory.
$ git clone git@gitlab.na.nccgroup.com:jheath/tracy.git $GOPATH/src/
```
### Build it
```bash
$ cd $GOPATH/src/tracy
# Install the dependencies.
$ make deps 
$ dep ensure -v #takes time!
# Install or build it
$ go install . 
```

### Troubleshooting
Why is this building so slow!?!!! It's because the `dep` program is pulling all the source
files required to build the program and the `go install` program is compiling
all the dependencies in `/vendor`. Luckily, if you install tracy once, these dependencies
should be pulled, cached, and compiled. One successive builds and installs, they will
be used and *should* be much faster. If using `go run main.go`, dependencies are recompiled
every time and will be slow every time. Consider installing or building tracy so
startup times are not super long.

# Extension Setup
## Command Line (Chrome)
Loading the extension from the command line requires the setup of some environment
variables, but simplifies overall setup. Make sure to keep note of the actual chrome
executable that is called on the machine and change the `CHROME` environment
variable accordingly. Binaries may be look like `chrome.exe`, `chrome`, `chromimum`.
For example, my system uses `google-chrome-stable`. Also, make sure the binary is
in your path.
```bash
$ export CHROME="chromium"
$ export EXT_PATH="$GOPATH/src/tracy/plugin"
# Run chrome, loading the extension.
$ $CHROME --load-extension=$EXT_PATH
```
## Chrome
Go to the 'Extensions' page of Chrome:


![chrome-extensions](/uploads/e088827b088062eb887b09884c3aa381/chrome-extensions.gif)


Make sure developer options is turned on and load the extension:


![load-plugin-chrome](/uploads/36f1e05aa41db5787c6bc8c7799b8d62/load-plugin-chrome.gif)


## Firefox
Navigate to 'about:debugging' and load a temporary add-on:


![load-plugin-firefox](/uploads/835cd97533e51e23ef62cf639498a458/load-plugin-firefox.gif)

# Workflow
## Default Configurations
* Tracer proxy runs at http://127.0.0.1:7777
* Tracer API runs at http://127.0.0.1:8081
  * See documentation in the "tracer" package for routes
* Tracer UI runs at http://127.0.0.1:8081/

## Burp Setup
The tracer proxy does not require Burp, but it is intended to be used during the
initial documentation phase of a web application penetration test. It is likely
that Burp will be used throughout the engagement, so proxying Burp through the tracer
proxy allows us to retain all the information collected during documentation. It
also allows for using Burp to inject tracer strings into tailored inputs, such as
headers or Intruder payloads.


![burp-config](/uploads/0111f7bf6d0625f0c3eb92e8a644c122/burp-config.png)


As normal when using Burp, configure the web browser to proxy its HTTP traffic
through the desired Burp listening port.

## Usage
The entire workflow for the extension involves inserting "tracer strings" into the
web page being tested. A tracer string is a special string that the tracer proxy knows 
about and can look for in HTTP requests. When the tracer proxy finds a tracer string
in a request, it replaces the tracer string with its corresponding payload. For example,
the ``{{PLAIN}}`` tracer string has a payload of randomly alphabetical characters, while
the ``{{XSS}}`` tracer string has a payload of alphabetical and special characters,
such as `<`, `<`, and `&`. 

While navigating a web application, the extension will highlight potential fields 
of interest with a red box and a ladybug icon. The tester can click the ladybug
to fill the input field with the default tracer string. Usually, this will look like
`{{XSS}}` or `{{PLAIN}}`. For a listing of the various tracers and their payloads,
see the section below.


![how-it-works-extension](/uploads/334c02bb4570e872b298b4cead2419ba/how-it-works-extension.gif)


Tracer strings should be chosen wisely, as the server of the web application might 
not accept all types of tracer string payloads as input. For example, email form
fields often have strict input validation and will probably not accept an 
``{{XSS}}`` payload. However, it may accept a ``{{PLAIN}}`` tracer string acting
as the alias to a known email address:


![troubleshooting-tracer-strings](/uploads/4b3bb0660baa50db2a03434926f9b8b1/troubleshooting-tracer-strings.gif)


After a tracer string has been added to an input field, the tester will submit the
form. The tracer proxy will find any tracer strings
in the request and replace them with their corresponding tracer string payload. 
Any time these random values are spotted in a potential sink location (DOM write,
server response, `eval` invocation, etc.), an event is triggered by the proxy or
the extension. These events can be viewed in the API UI located at 
http://127.0.0.1:8081. 

The UI shows all tracer strings that have been added to the web application and
the locations where they have triggered events. Additionally, there is a tracer API
exposed at http://127.0.0.1:8081 that can be used to build more complex UIs or programs
to analyze the sinks and sources of an application after all the data has been collected.
The API documentation can be found in the `README.md` file located in the "tracer"
package.


![how-it-works-ui](/uploads/001bc23d20c9a785ffeb1fa1c6d8630f/how-it-works-ui.gif)

## Tracer Strings
* `{{PLAIN}}`: A randomly generated 10 byte string only containing upper and lower
case letters from the English alphabet.
* `{{XSS}}`  : A `{{PLAIN}}` payload concatenated with a static string of `"'><`. Can
be used to spot cases of tracers that are not output encoded before being written
to the DOM.

## Advanced Usage
If Burp is being proxied through the tracer proxy, Burp's functionality can be
leveraged to insert tracer strings into more specific areas of requests that might
be difficult to reach by navigating the web application. The below clip demonstrates
how this can be done with Interceptor, but this technique can be applied to other
Burp features, such as Repeater, Intruder, and any of the Burp Extension APIs:


![burp-injection](/uploads/7db29d07cc079711d5c76494601e65b5/burp-injection.gif)
