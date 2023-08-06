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

3.What is the IP address of your computer?






