# General information

Xabber for Webb - web XMPP client written in JavaScript. It is intended to be run in browser, and is a one page application. 

Main repository is located at [https://github.com/redsolution/xabber-web](https://github.com/redsolution/xabber-web)

## Installation and setup

1. Clone this repository.


2. Create index.html (or choose any other *.html name) file in target directory, configure client parameters. Repository provides sample HTML files: [example_index.html](https://github.com/redsolution/xabber-web/blob/master/example_index.html) for production and [example_dev.html](https://github.com/redsolution/xabber-web/blob/master/example_dev.html) for development.

Configuration parameters are to be provided as arguments to `xabber.configure()` function.

* **CONNECTION_URL** - URL service used to connect to XMPP server. _This is a required parameter._
* **LOG_LEVEL** - determines amount of data to be shown in browser console log. Default value is 'ERROR'.
    - 'NONE' - do not log anything;
    - 'ERROR' - log only serious errors (recommended for production);
    - 'WARN' - log warnings and errors;
    - 'INFO' - log verbose data (recommended for development);
    - 'DEBUG' - log all data.
* **DEBUG** - true/false. If set to true, `xabber` object would be accessible from browser console. It is a main object of a client. Some dependent modules (`constants`, `templates`, `utils` and others) would also be available. Default value is false.
* **XABBER_ACCOUNT_URL** - URL of main page of [Xabber Account](https://www.xabber.com/account/). Default value:  'https://www.xabber.com/account'
* **API_SERVICE_URL** - URL API for authorisation in Xabber Account and for settings synchronisation. Default value is 'https://api.xabber.com/api/v1'
* **USE_SOCIAL_AUTH** - true/false, if set to true, Social Authorisation to Xabber Account is available. Default value is true.
* **DEFAULT_LOGIN_SCREEN** - 'xabber' or 'xmpp', which auth type would be displayed first on welcome screen. Default value is 'xabber'.
* **STORAGE_NAME_ENDING** - used only for development. String value that allows running several tabs with web client in one browser. Every tab would have independent localStorage database. Value must be unique. Default value is empty string. 

The only required parameter is **CONNECTION_URL**.

Configuration example:
<pre><code class="javascript">
    <script>
        require(["xabber"], function (xabber) {
            xabber.configure({
                CONNECTION_URL: 'wss://web.xabber.com/websocket',
                LOG_LEVEL: 'WARN',
                DEBUG: true,
                XABBER_ACCOUNT_URL: 'http://localhost:9000/account',
                API_SERVICE_URL: 'http://localhost:9001/api/v1',
                STORAGE_NAME_ENDING: 'mydev1'
            });
            xabber.start();
        });
    </script>
</code></pre>

## Setting up developer environment

1. Install node.js and npm.
2. Install dependencies:

`make deps-install` - install

`make deps-flush` - delete

3. Launch development web-server:
`make httpserver`
Web client would be accessible at [http://localhost:8000/<file_name>.html](http://localhost:8000/<file_name>.html) URL
4. Build js/css for production (files dist/xabber.min.js and dist/xabber.min.css):
`make minify`