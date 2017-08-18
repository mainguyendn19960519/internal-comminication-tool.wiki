**1.  DEEFINE WEBRTC (Web Real-Time Communication)**

*  As a web API developed by the World Wide Web Consortium (W3C).
*   The ability to support browser Communicate with each other via Video Call, Voice Call or Peer-to-Peer data transfer without the browser having to install plugins or other support software from the outside.
*  Includes standards and protocols that allow web browsers to perform directly real-time multimedia features such as voice calls, picture messages, and data transfers via the API JavaScript.

**2.  SUPPORT FOR APP?**

   We can build library for Windows platform, Mac OS X, Linux, Android và iOS

**3.  WEBRTC'S INGREDIENT AND OPERATION PROCEDURE**

It provide 3 main APIs:
*  getUserMedia: Enable browser access to camera or microphone to retrieve audio visual data for transmission.
*  RTCPeerConnection: Used to install video call / voice call for transmission.
*  RTCDataChannel: Enable browser to share peer-to-peer data.

**Steps to run WebRTC applications:**

          *  Use getUserMedia API to access camera and microphone
          *  Get network information such as IP addresses, ports, and exchange that information with other peers (peers you want to connect to) to create a 
              connection even if it is blocked by NATs or firewalls.
          *  Use RTCPeerConnection and RTCDataChannel for voice call / video call or data sharing after a peer-to-peer connection.

**4.  EXAMPLE ABOUT WEBRTC**

![](http://192.168.122.24/dek-lab/dek-comm-tool/uploads/5d58939774a80d9cccb62184f3f34b55/flow_webRTC__1_.png)

**1** - The first, we need a Server (Signaling). Server only transfer message

**2** - R and M must know each other's address (same as skype id)

**3** - Both R and M must initialize MediaStream to call each other. Then R will initialize the media stream

**4** - R sends a message to EM (sends to the server and the server transfers that message to M) to wake up M asks it is available?

**5** - M get up (get the message) setup media stream local and some things needed to use WebRTC

**6** - M send message back to R (Server transfer message) said to be ready to connect

**7** - After that, R initializes the RTCPeerConnection object and creates a createOffer () with M (do not post anything here, just create an offer).

**When initializing the peer connection with createOffer successfully, R will receive a call back with the RTCSessionDescription's information..**

**8** - M receives and also creates a RTCPeerConnection and calls the setRemoteDescription function with information of R, then calls back createAnswer

**9** - After receiving the SessionDescription of M then R does the same thing as above, setRemoteDescription

**10** - And from here R and M freely connect (establish Peer-to-Peer connection)









