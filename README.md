# EX01 Developing a Simple Webserver

# Date:
21-11-2026
 
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
```
from http.server import HTTPServer, BaseHTTPRequestHandler
content = """
<html>
    <head>
        <title>Lap Config</title>
    </head>
    <body>
        <h2> Rithicka B </h2>
        <h2> 26015841 </h2>
        <table border="4">
            <caption>
                Lap Config
            </caption>
            <tr>
                <th>SN</th>
                <th>Category</th>
                <th>Details</th>
            </tr>
            <tr>
                <td>1</td>
                <td>Device Name</td>
                <td>TL15-53M-G2</td>
            </tr>
            <tr>
                <td>2</td>
                <td>Processor</td>
                <td>Intel(R) Core(TM) 5 210H (2.20 GHz)</td>
            </tr>
            <tr>
                <td>3</td>
                <td>Installed RAM</td>
                <td>T6.0 GB (15.7 GB usable)</td>
            </tr>
            <tr>
                <td>4</td>
                <td>Graphics Card</td>
                <td>Intel(R) Graphics (128 MB)</td>
            </tr>
            <tr>
                <td>5</td>
                <td>Stroage</td>
                <td>104 GB of 477 GB used</td>
            </tr>

        </table>
    </body>
</html>
"""
class myhandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Client request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())
server_address = ('',8000)
httpd = HTTPServer(server_address,myhandler)
print("my own webserver is running successfully...")
httpd.serve_forever()

```

# OUTPUT:

web side:
![alt text](<Screenshot 2026-12-01 065940-1.png>) 
server side:
![alt text](<Screenshot 2026-12-01 070022-1.png>)

# RESULT:
The program for implementing simple webserver is executed successfully.
