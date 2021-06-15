
*   <span style="text-decoration:underline;">Background/Research</span>
    *   All that the Internet really is is a ton of requests and responses being sent across different locations
    *   “The web” refers to a particular **subset** of these requests and responses — responses transformed over the web
    *   More specifically, the “World Wide Web” refers to any HTTP requests and responses — i.e. requests & responses formatted using the Hypertext-Transfer-Protocol, a particular format used to transmit **web resources**
        *   **Web pages** (Hypertext documents w/ HTML)
        *   Images
        *   Audio
        *   Text (used to provide information)
        *   Any other downloadable media
    *   These resources are identified using URLs, which provide information about:
        *   Corresponding IP address of the **web server** to connect to
            *   **Web server**: Computer literally storing the information that the request wants
        *   Information about the request (URL arguments, etc.)
    *   This tool provides an idea of what happens geographically when a request is made and a response is provided
        *   **Focus on the fact that there are NO DEDICATED PATHWAYS**
    *   Data transmission steps (HTTP-specific)
        *   TCP breaks up data into **packets** 
        *   DNS (phonebook) converts domain → IP, & IP layer/header is wrapped (return address & destination)
        *   Each packet is routed to the destination (**data center**) via IP
            *   Route depends on:
                *   Congestion/traffic
                *   Politics
                *   Cost
            *   [For simplicity purposes] I will make it random to not overcomplicate things
                *   Not necessarily most direct
                *   But should be **direct enough**
            *   **Should I show the retransmission of packets too?**
            *   [If overseas] One of the fiber optic 
            *   <span style="text-decoration:underline;">Steps to Routing</span>
                *   [Outer ring] Zoom in:r Data is sent via **radiowaves** to nearest cell tower/router
                *   [Middle ring] Internet Hub
                *   [Inner ring] Internet backbone — transmitting over long distances
        *   Destination retrieves the data from some **SSD**
            *   Might need to use headers to determine particular website to download
        *   **Data center** sends response back to return address, repeating process
    *   <span style="text-decoration:underline;">Auxiliary Research</span>
        *   <span style="text-decoration:underline;">Steps to Routing</span>
            *   Step 1: Data is transmitted from device → router OR cell tower
                *   Data representation: Binary, as radio waves OR electric, through ethernet cables
                *   How does a wave carry binary information?
                    *   One frequency represents 0
                    *   Another frequency represents 1
                    *   Receiver detects frequency ⇒ Data is received
            *   Step 2: Router/cell tower transmits data → “Internet hub” or “Internet Exchange Points” (ISP) using ISP wires
                *   Data representation: Binary, as electrical wires
                    *   Pulses of electricity
                    *   Much faster
            *   _Now, the data is actually connected to the Internet_
            *   Step 3 (the actual Internet): Internet hub transmits data long distances via “Internet backbone”
                *   Data representation: Binary, as fiber optic wires (transmit using **light**, not electricity ⇒ very fast)
                *   [International] Oceanic fiber optic cables are used
