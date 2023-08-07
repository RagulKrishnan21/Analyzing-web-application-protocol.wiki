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







