Welcome to the Ip-assignment-2 !

[Analyzing Web Application Protocol-HTTP](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#analyzing-web-application-protocol-http)

Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very short and contains no embedded objects. Do the following:

Start up your web browser.

Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window. (We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured packets).

Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.

Enter the following into your browser http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html
Your browser should display a very simple, one-line HTML file.

Stop Wireshark packet capture.


[By looking at the information in the HTTP GET and response messages, answer the following questions.](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#by-looking-at-the-information-in-the-http-get-and-response-messages-answer-the-following-questions)

[1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?](https://github.com/kishore0804/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#1-

is-your-browser-running-http-version-10-or-11-what-version-of-http-is-the-server-running)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/80e67061-8044-4b18-9772-af3008f302b0)


From the Above Screenshot, Both Browser and Server is running HTTP 1.1

[2. What languages (if any) do your browser indicate that it can accept to the server?](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#2-what-languages-if-any-do-your-browser-indicate-that-it-can-accept-to-the-server)

![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/8a65ef04-0592-4301-a0ee-b841765b9652)


From the Above Screenshot our browser indicates that it accepts en-US language to the server.

[3. What is the IP address of your computer? Of the gaia.cs.umass.edu server?](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#3-what-is-the-ip-address-of-your-computer-of-the-gaiacsumassedu-server)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/01d363fc-cb75-4ecd-94fa-7e1ea2fdeb1d)


From the Above Screenshot, IP Address of Computer: 10.11.137.245 IP Address of gaia.cs.umass.edu server: 128.119.245.12

[4. What is the status code returned from the server to your browser?](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#4-what-is-the-status-code-returned-from-the-server-to-your-browser)

![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/06d2ac91-0a7c-4d51-b085-f3ecb2015d2e)

From the Above Screenshot, The status code returned from the server to your browser is HTTP/1.1 200 OK\

[5. When was the HTML file that you are retrieving last modified at the server?](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#5-when-was-the-html-file-that-you-are-retrieving-last-modified-at-the-server)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/7d99368f-df8b-48fe-ba0c-1778e70cbfc9)


From the Above Screenshot, The HTML file that are retrieved last modified at the server is Last-Modified: Fri, 04 Aug 2023 05:59:02 GMT\r\n

[6. How many bytes of content are being returned to your browser?](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#6-how-many-bytes-of-content-are-being-returned-to-your-browser)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/0cdc7dd8-fe1e-4a7e-b0c1-5ac0afba551b)


From the Above Screenshot, The Content length is 128. (File Data:128 bytes).

[7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#7-by-inspecting-the-raw-data-in-the-packet-content-window-do-you-see-any-headers-within-the-data-that-are-not-displayed-in-the-packet-listing-window-if-so-name-one)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/e37526d1-a1b6-412b-9ba5-07bb95471169)


Since the Line Based Text Data showing the exact content as on the website, there is no encryption on the website.

[8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#8-inspect-the-contents-of-the-first-http-get-request-from-your-browser-to-the-server-do-you-see-an)
“IF-MODIFIED-SINCE” line in the HTTP GET? 
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/39ee00f3-697b-4000-b3df-dca6dee0feb8)


From the Above Screenshot, IF-MODIFIED-SINCE line is not present in the first HTTP GET request from browser to the server.

[9. Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#9-inspect-the-contents-of-the-server-response-did-the-server-explicitly-return-the-contents-of-the-file-how-can-you-tell)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/dee7fd7c-5a1d-4f2e-a808-6dfd561f24aa)


From the Above Screenshot, Server is explicitly returning the contents of the file that can be viewed in Line-based text data: text/html (10 lines)

[10. Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED SINCE:” header?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#10-now-inspect-the-contents-of-the-second-http-get-request-from-your-browser-to-the-server-do-you-see-an-if-modified-since-line-in-the-http-get-what-information-follows-the-if-modified-since-header)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/c799236f-ee70-4dc2-aa93-0a4f27f4792a)


From the Above Screenshot, IF-MODIFIED-SINCE line is present, If-Modified-Since: Fri, 04 Aug 2023 05:59:02 GMT\r\n

[11. What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#11-what-is-the-http-status-code-and-phrase-returned-from-the-server-in-response-to-this-second-http-get-did-the-server-explicitly-return-the-files-contents-explain)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/052404ce-1914-4e25-8e2a-7d399f17a024)


From the Above Screenshot, the HTTP status and phrase returned from the server in response is HTTP/1.1 304 Not Modified\r\n

[12. How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?](https://github.com//IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#12-how-many-http-get-request-messages-did-your-browser-send-which-packet-number-in-the-trace-contains-the-get-message-for-the-bill-or-rights)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/f8870d5c-41f6-4469-b484-950cef4971bf)


From the Above Screenshot, 2 HTTP GET request messages is sent to the server, Packet number 204 Contains the GET message for the Bill or Rights.

[13. Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#13-which-packet-number-in-the-trace-contains-the-status-code-and-phrase-associated-with-the-response-to-the-http-get-request)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/e30103b4-c1da-4bf0-88ab-a19cbf2f1e40)


From the Above Screenshot, Packet number 224 contains the status code 200 and phrase associated with the response to the HTTP GET request is HTTP/1.1 200 OK (text/html)

[14. What is the status code and phrase in the response?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#14-what-is-the-status-code-and-phrase-in-the-response)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/063d5238-f88c-4765-a58f-0cbcda15a2f8)


From the Above Screenshot, The Status code and phrase in the response is 200 OK

[15. How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#15-how-many-data-containing-tcp-segments-were-needed-to-carry-the-single-http-response-and-the-text-of-the-bill-of-rights)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/678f9035-e3da-4e6e-9da5-f78240833453)


From the Above Screenshot, 4 data TCP Segment is needed to carry the single HTTP Response 1460,1460,1460,480 for a total of 4860 Bytes.

[16. What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#16-what-is-the-servers-response-status-code-and-phrase-in-response-to-the-initial-http-get-message-from-your-browser)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/3c9d18cc-6fac-40bc-a17d-a58c98086bbf)


From the Above Screenshot, Server's response to the initial HTTP GET message is 401 Unauthorized.

[17. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?](https://github.com/6701/IP_Lab_Assignment_2/wiki/IP-EXPERIMENT-3#17-when-your-browser-sends-the-http-get-message-for-the-second-time-what-new-field-is-included-in-the-http-get-message)
![image](https://github.com/kishore0804/Ip-assignment-2/assets/109405629/4fdc94c0-531f-4041-b1a1-19848c485658)


From the Above Screenshot, Authorization Field is added along with the credentials that we entered, In the First HTTP GET message Authorization Field is Missing in the HTTP Column.
