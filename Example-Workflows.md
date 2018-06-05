## A simple Workflow
The simplest workflow requires the following elements:

* A browser with configurable proxy settings
* Tracy installed and running using the [documentation](https://github.com/nccgroup/tracy/wiki/Getting-Started)

With the browser set up to proxy through `tracy` and `tracy` listening, map out the application as you normally would.
This involves clicking buttons, signing up for accounts, editing form fields. Basically, gather as much information 
about the features of the application as possible. While mapping the application, use `tracy`

## Burp Setup
The `tracy` proxy does not require Burp, but it is intended to be used during the
initial documentation phase of a web application penetration test. It is likely
that Burp will be used throughout the engagement, so proxying Burp through the `tracy`
proxy allows the tester to retain all the information collected during the mapping-the-application phase. It
also allows for using Burp to inject tracer strings into tailored inputs, such as
headers, Intruder payloads, Repeater tabs, and hidden form fields which would otherwise be difficult from 
the web application UI. To set up an upstream proxy from Burp to `tracy`, follow the instructions
[here](https://support.portswigger.net/customer/portal/articles/2363078-burp-suite-options-upstream-proxy-servers).
As normal when using Burp, configure the web browser to proxy its HTTP traffic through the desired Burp listening port.