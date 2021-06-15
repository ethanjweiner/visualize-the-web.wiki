


*   <span style="text-decoration:underline;">Features</span>
    *   Map includes:
        *   [Blue marker] Your location (using client IP)
            *   At this location, the user makes the request
            *   _Customize marker_
        *   [Black markers] Routers — information is transmitted
            *   Locations of routers are confined to be in the land
            *   User can use a slider to generate any # of routers
                *   N.B. Not representative of the actual # of routers
            *   Use a **recursive function** to draw a line to the destination
                *   [Accumulation] Draw line to the nearest router
                *   [Recursion] Draw path from nearest router to destination
            *   _Customizer markers as router cartoons_
        *   [Red marker] Server’s location (using server IP / DNS)
            *   At this location, the response is generated
            *   The response is then sent back to the user (in an envelope)
            *   _Customizer marker as WEBPAGE ICON?_
        *   [Packet icons] Show each packets routes, taking different pathways
            *   Show the fractional representation (e.g. 3/100) for each packet being transmitted
            *   Looks like an envelope?
        *   The envelope
            *   IP layer on outside
            *   [If HTTPS] Data should be encrypted w/ a “lock”
    *   User can make a request to any valid site
    *   Using the IP address of the domain (translated using DNS), the visualizer 
    *   [Optional] Show individual transmission of packets?