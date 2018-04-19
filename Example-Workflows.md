## Burp Setup
The tracer proxy does not require Burp, but it is intended to be used during the
initial documentation phase of a web application penetration test. It is likely
that Burp will be used throughout the engagement, so proxying Burp through the tracer
proxy allows us to retain all the information collected during documentation. It
also allows for using Burp to inject tracer strings into tailored inputs, such as
headers or Intruder payloads.

As normal when using Burp, configure the web browser to proxy its HTTP traffic
through the desired Burp listening port.
## Advanced Usage
If Burp is being proxied through the tracer proxy, Burp's functionality can be
leveraged to insert tracer strings into more specific areas of requests that might
be difficult to reach by navigating the web application. The below clip demonstrates
how this can be done with Interceptor, but this technique can be applied to other
Burp features, such as Repeater, Intruder, and any of the Burp Extension APIs: