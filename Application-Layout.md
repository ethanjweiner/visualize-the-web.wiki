


*   <span style="text-decoration:underline;">Application Layout</span>
    *   Use Python & Flask to run any HTTP requests (in a sense, we are creating a backend API that provides the **ip, location, & information** of any request)
        *   Why am I creating a separate backend API, rather than just using a pre-built API?
            *   Receive just the information we need about the HTTP requests
            *   Need to tack on the associated IP & location
            *   Want to keep all code associated with extracting the location in the backend (security reasons: client shouldn’t be able to alter the inputted ip address)
        *   Receive the request **method & action** via a form
        *   Proceed to manually make an AJAX request **using the form data**
        *   Analyze the request
        *   Retrieve associated IP & location
        *   Parse any responses
        *   Send any response/request information back to Vue (**by returning the request to Vue**)
    *   Use Javascript & Bootstrap to setup the front-end
        *   Display fiber optic cables
        *   Routing recursion can occur through this
        *   Receive any information about the request/response
        *   Display the associated requests & responses
        *   Use Google Maps API to provide locations for requests & responses
        *   _No need to use Vue_
        *   Use external JS scripts to enable Google Maps functionality
    *   Google Maps API
        *   Mark locations of clients
        *   Mark locations of hosts
        *   Mark locations of routers (randomly generated)
    *   <span style="text-decoration:underline;">MAIN STEPS</span>
        *   [Client-side] Request is made w/ form
        *   [Server-side] Form data is used to make a new request
        *   [Server-side] **request-info** is parsed, including host ip, location, size, method, action, etc.
        *   [Server-side] **response-info** is parsed, including host ip, location, size, type, status, response body, etc.
        *   [Server-side] **Template** is rendered with this **request-info** and **response-info** (call render_template)
        *   [Client-side] Information from template is passed to the Google Maps API to create the corresponding animations
            *   **First: **Perform request, using **request-info**
                *   Automatically zoom out so that the entire pathway can be seen
                *   **For each packet: **Draw a pathway through routers using a **polyline to represent the path**
                *   Determine the line first by using a recursive route() function
                *   Animate the polyline: [https://stackoverflow.com/questions/16800865/animate-google-maps-polyline](https://stackoverflow.com/questions/16800865/animate-google-maps-polyline)
                *   Animate the packet (envelope) at the end of the polyline, by changing the offset
            *   **Second**: Perform response, using **response-info**
                *   _Same steps, just as a response_