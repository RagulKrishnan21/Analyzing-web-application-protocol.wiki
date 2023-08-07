# **Analyzing web application protocol**

1. Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very short and contains no embedded objects. Do the following:

2. Start up your web browser.

3. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window. (We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured packets).

4. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.

5. Enter the following into your browser http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html Your browser should display a very simple, one-line HTML file.

6. Stop Wireshark packet capture.


![Screenshot (91)](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/2859baa5-506a-46dd-962b-171cf76b5302)

**By looking at the information in the HTTP GET and response messages, answer the following questions.**

1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?
**Browser version**
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/44060b1f-78f3-43f7-bdc9-b8bfa0dcef44)
**Server version**
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/81a9f30a-b28b-4eb2-bee0-7441790e61c6)


2.What languages (if any) do your browser indicate that it can accept to the server?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/083ed4ef-b868-487d-a827-630ae52159b5)

3.(a) What is the IP address of your computer?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/e395511e-1f6c-4f3f-a1a8-5af76018cb20)

(b) What is the IP address Of the gaia.cs.umass.edu server?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/93f7308a-902c-43d3-86e9-b16518201e34)

4.What is the status code returned from the server to your browser?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/32985624-a87f-4899-9d2c-882bffadef19)

5.When was the HTML file that you are retrieving last modified at the server?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/28ae1c52-b755-49f1-b712-5bf312cb0d6e)

6.How many bytes of content are being returned to your browser?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/8b167d03-c3ed-4d9b-a672-1e741d522079)

7.By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/fe38085a-f1b6-4685-8893-ecc8fea1dc01)

**2. Before performing the steps below, ensure your browser’s cache is empty.**

8.Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?

**NO**
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/ae087dda-51b2-4c11-ae38-279753539e20)

9.Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/4ef57504-7e83-4a05-af60-df5444aa9328)

10.Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED SINCE:” header?
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/f98d363f-4a2b-4b58-b0dd-c148ab3462c7)


11.What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.
The server didn't return the file's of the contents since the browser loaded it from the cache
![Screenshot (106)](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/b134f3d5-baec-4190-b1a5-afc31d01a664)

**3. Start up your web browser, and make sure your browser’s cache is cleared.**

12.How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?

No.of. GET request: 02 PACKET NUMBERS: 45,57

![Screenshot (108)](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/31d53a2f-1288-4438-8d28-f6daf0adbef5)

13.Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?

PACKET NUMBER: 57
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/14b4815a-8c59-4c92-bc47-e49a92685e19)

PACKET NUMBER: 94
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/1351a952-afb6-487a-9ee0-c9c2376bbf38)

14.What is the status code and phrase in the response?
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/14b4815a-8c59-4c92-bc47-e49a92685e19)

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/1351a952-afb6-487a-9ee0-c9c2376bbf38)

15.How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?
TCP sengments needed to carry single HTTP response: 4
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/9ba75e81-9d7a-44aa-9d3f-1fe01cab964a)

16.What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?
![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/2f85acfb-0b2a-44ad-9278-1b98e89fc320)


17.When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?

![image](https://github.com/RagulKrishnan21/Analyzing-web-application-protocol/assets/140303514/79390ccc-7383-4837-8f7b-a973819050cf)










