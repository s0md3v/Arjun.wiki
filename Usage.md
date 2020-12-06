#### Scan a single URL

To find `GET` parameters, you can simply do:

`python3 arjun.py -u https://api.example.com/endpoint -m GET`

Similarly, use `-m POST` for `POST` and `-m JSON` to look for `JSON` parameters in POST request. Requests are `GET` by default.

#### Import multiple targets

Arjun supports importing targe from BurpSuite log, simple text file and raw request files. To import any of these file types, specify the file's path with `-i` and Arjun will automatically detect the data type and import it.

`python3 arjun.py -i targets.txt`

> **Note:** Uncheck the "base64" option while exporting items in Burp Suite.

#### Multi-threading
Arjun uses 2 threads by default but you can tune its performance according to your network connection and target allowance.

`python3 arjun.py -u https://api.example.com/endpoint -t 22`

#### Delay between requests
You can delay the request by using the `-d` option as follows:

`python3 arjun.py  -u https://api.example.com/endpoint -d 2`

#### Request timeout
You can specify HTTP requests timeout with the `-T` option as follows:

`python3 arjun.py  -u https://api.example.com/endpoint -T 10`

#### Handle rate limits
`--stable` switch sets the number of threads to `1` and introduces a random delay of 6 to 12 seconds between requests.

`python3 arjun.py  -u https://api.example.com/endpoint --stable`

#### Include persistent data
Let's say you have an API key that you need to send with every request, to tell Arjun to do that you can use the `--include` option as follows:

`python3 arjun.py  -u https://api.example.com/endpoint --include 'api_key=xxxxx'`

OR

`python3 arjun.py  -u https://api.example.com/endpoint --include '{"api_key":"xxxxx"}'`

To include multiple parameters, use `&` to separate them or pass them as a valid JSON object.

#### Save output to a file
You can save the result in a JSON format by using the `-o` as follows:

`python3 arjun.py -u https://api.example.com/endpoint -o result.json`

#### Control query/chunk size
By default, Arjun includes 500 parameters in the request which can sometimes exceed the maximum URL length limit for some servers. You can handle such cases with the `-c` option by specifying the number of parameters to be sent at once.

`python3 arjun.py -u https://api.example.com/endpoint -c 250`

#### Collect parameter names from passive source

You can collect parameter names for a domain (not subdomain) from CommonCrawl, Open Threat Exchange and WaybackMachine and check if they exist on your targets.

`python3 arjun.py https://api.example.com/endpoint --passive example.com`

#### Use custom HTTP Headers
You can simply add custom headers from command line separated by `\n` as follows:

`python3 arjun.py -u https://api.example.com/endpoint --headers "Accept-Language: en-US\nCookie: null"`

Using the `--headers` option without any argument will open your text editor (default is 'nano') and you can simply paste your HTTP headers there and press `Ctrl + S` to save.

![headers demo](https://image.ibb.co/jw5NgV/Screenshot-2018-10-27-18-45-32.png)

> **Note:** Arjun uses `nano` as the default editor for the prompt but you can change it by tweaking `/core/prompt.py`.