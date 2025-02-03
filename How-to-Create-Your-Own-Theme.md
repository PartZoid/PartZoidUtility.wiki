# DOC IS CURRENTLY UNDER CONSTRUCTION. SOME PARTS MAY NEED PROOFREAD
# DOC IS CURRENTLY UNDER CONSTRUCTION. SOME PARTS MAY NEED PROOFREAD

## Prerequisite
OS: Windows 11
Recommended IDE: Visual Studio Code

## Sample Reference Theme
This is the sample theme that you'll be creating for this tutorial. You can use it as a reference:
[Sample.zip](https://github.com/user-attachments/files/15893106/Sample.zip)

## Order of Execution
This is the order of execution flow chart to help you wrap your head around how the theme interacts with PartZoid Utility:
![Untitled Diagram (2)](https://github.com/user-attachments/assets/16732467-4c52-4163-9cfa-c6a1b0740fd6)

## Step 1. Create '_info.json'
Create '_info.json' in your root folder. This file contains the theme's name, author, etc. as well as customization option and put this code inside your '_info.json' file as an example:

```json
{
	"title": "Sample",
	"author": "Your name",
	"project_url": "https://github.com/PartZoid/PartZoidUtility/wiki/How-to-Create-Your-Own-Theme",
	"version": 1,
	"description": "Sample to play around with",
	"customizations" :
	[
		{
			"name": "Media Type",
			"description": "Debug file input",
			"type": "media",
			"media_formats": "image/png, image/jpeg, image/gif, video/mp4"
		},
		{
			"name": "Range Type",
			"description": "Debug range input",
			"type": "range",
			"default": "0",
			"range_min": "-100",
			"range_max": "100"
		},
		{
			"name": "Dropdown Type",
			"description": "Debug dropdown input",
			"type": "dropdown",
			"default": "0",
			"dropdown_choices": ["Item 1 (without subcustomization)", "Item 2 (with subcustomization)"]
		},
			{
				"parent": "Dropdown Type",
				"parent_value": "1",

				"name": "Sub item for Item 2",
				"description": "Debug dropdown for Item 2",
				"type": "dropdown",
				"default": "1",
				"dropdown_choices": ["one", "default"]
			},
		{
			"name": "Toggle Type",
			"description": "Debug toggle input",
			"type": "toggle",
			"default": "true"
		},
		{
			"name": "Palette Type",
			"description": "Debug palette input",
			"type": "palette",
			"default": "#ffffff"
		},
		{
			"name": "Singleline Type",
			"description": "Debug Singleline input",
			"type": "singleline",
			"default": "Default text for singleline"
		},
		{
			"name": "Multiline Type",
			"description": "Debug Multiline input",
			"type": "multiline",
			"default": "Default text for multiline"
		}
	]
}
```

## Step 2. Create Blank HTML File
Create a blank HTML file called 'index.html' in your root folder. This is the file PartZoid Utility will load when your theme is selected. Put this code inside your 'index.html' file as an example:

```html
<html>
    <head></head>
    <body>
        <pre id="start"></pre>
        <pre id="customization_update"></pre>
        <pre id="fixed_update"></pre>
        <pre id="rapid_update"></pre>
    </body>
</html>
```

## Step 3. Calling the Initialization Function
To receive any data from PartZoid Utility, you need to call the built-in OnInitialize(json) function. We recommend you calling that in the window.onload event:

```html
<html>
    <head>
        <script>
            window.onload = () =>
            {
                var init_data = {
                    cpu: true,          	// should cpu data be retrieved?
                    gpu: true,          	// should gpu data be retrieved?
                    ram: true,          	// should ram data be retrieved?
                    storage: true,      	// should storage data be retrieved?
                    network: true,      	// should network data be retrieved?
                    motherboard: true,  	// should motherboard data be retrieved?
                    frame: true,        	// should frame data be retrieved?
                    audio: true,        	// should audio data be retrieved?

                    rapid_interval: 120,        // how often (in millisecond) should the OnRapidUpdate function be called
                }
                Initialize(init_data);		// Initialize() function should called to tell PartZoid Utility what to listen for
            }
        </script>
    </head>
    <body>
        <pre id="start"></pre>
        <pre id="customization_update"></pre>
        <pre id="fixed_update"></pre>
        <pre id="rapid_update"></pre>
    </body>
</html>
```

## Step 4. Use the Data!
To handle the data from PartZoid Utility, you need to create function called:
 - OnStart(json): recieve data that won't change such as the CPU name
 - OnCustomizationUpdate(json) : receive data of all customization options
 - OnFixedUpdate(json): receive data that regularly change, ie. CPU load usage
 - OnRapidUpdate(json): receive data that changes frequently, ie. audio spectrum
Each of the those function will receive different type of data. 

Below are examples of the data that PartZoid Utility pass on to your theme

```html
<html>
    <head>
        <script>
            window.onload = () =>
            {
                var init_data = {
                    cpu: true,          	// should cpu data be retrieved?
                    gpu: true,          	// should gpu data be retrieved?
                    ram: true,          	// should ram data be retrieved?
                    storage: true,      	// should storage data be retrieved?
                    network: true,      	// should network data be retrieved?
                    motherboard: true,  	// should motherboard data be retrieved?
                    os: true			// should os data be retrieved?
                    frame: true,        	// should frame data be retrieved?
                    audio: true,        	// should audio data be retrieved?

                    rapid_interval: 120,        // how often (in millisecond) should the OnRapidUpdate function be called
                }
                Initialize(init_data);		// Initialize() function should called to tell PartZoid Utility what to listen for
            }

            /* OnStart() only be called ONCE at the beginning by PartZoid Utility */
            function OnStart(json) 
            {
                document.getElementById('start').innerText = JSON.stringify(json, null, "\t");
				
                /* The json data that PartZoid Utility will send to the OnStart(json) function
                json = 
                {
                    "cpu": 
                    {
                        "manufacturer": "Intel",	// Company that made the CPU | ie. AMD, Intel
                        "family": "Core Ultra 7",	// Family of the CPU | ie. Core i5, Ryzen 9
                        "model": "265K",	        // Model of the CPU | ie. 12600k, R5 5600X
                    },
                    "gpu": 
                    {
                        "manufacturer": "NVIDIA",	// Company that made the GPU | ie. NVIDIA, AMD
                        "family": "RTX",		    // Family of the GPU | ie. RTX, RX
                        "model": "4060 TI",		    // Model of the GPU | ie. 3060 TI, 7900 XTX
                        "vram_total": 16		    // The total amount of VRAM on this GPU (in GB)
                    },
                    "ram": 
                    {
                        "capacity": 32,			    // The total amount of RAM in the system (in GB)
                        "formfactor": "DIMM",	    // Formfactor of the ram | ie. DIMM, SODIMM
                        "type": "DDR5",			    // Type of the ram | ie. DDR4, DDR5
                        "speed": 4800,			    // Speed the ram is running (in MHz)
                        "count": 4		            // Number of RAM modules
                    },
                    "storage": 
                    {
                        "capacity": 42,			    // The total amount of storage space (in TB)
                        "count": 4		            // The number of storage drives
                    },
                    "motherboard": 
                    {
                        "manufacturer": "ASRock",       // Company that made the motherboard | ie. ASUS, Gigabyte 
                        "model": "B560 Steel Legend"	// Model of the motherboard
                    },
                    "os": 
                    {
                        "build_number": "22621",	    // Build number of the operating system
                        "edition": "Windows 11 Pro",    // Edition of operating system | ie. Windows 11 Home
                        "boot": 1685994091		        // Time when the operating system booted up (in Unix second)
                    }
                }
                */
            }

            /* OnCustomizeUpdate() will be called once at the beginning and every time user changes a customization option */
            function OnCustomizeUpdate(json)
            {
                document.getElementById('customization_update').innerText = JSON.stringify(json, null, "\t");

                /* The json data that PartZoid Utility will send to the OnCustomizeUpdate(json) function
                json = 
                {
                    "customizations":   // list of all the customization option with the name and its value
                    [
                        {
                            "name": "Customization Option 1",
                            "value": null
                        },
                        {
                            "name": "Customization Option 1",
                            "value": "0"
                        }
                        ...
                    ]
                }
                */
            }

            /* OnFixedUpdate() will be called once per second by PartZoid Utility */
            function OnFixedUpdate(json)
            {
                document.getElementById('fixed_update').innerText = JSON.stringify(json, null, "\t");

                /* The json data that PartZoid Utility will send to the OnFixedUpdate(json) function
                json = 
                {
                    "cpu": 
                    {
                        "temperature": 36,		// temperature of the CPU (in celsius)
                        "voltage": 0.654,		// Average voltage of the CPU (in volts)
                        "power": 32,			// Power usage of the CPU (in watts)
                        "clock": 4.01,			// Core with the largest clock rate currently running (in GHz) [rounded to nearest hundredth digit]
                        "load": 14		        // Average load of all cores of the CPU (in percent)
                    },
                    "gpu": 
                    {
                        "temperature": 44,
                        "clock": 0.23,			// Clock the GPU is currently running at (in GHz) [rounded to nearest hundredth digit]
                        "power": 23,			// Power usage of this GPU (in watts)
                        "load": 2,		        // Load on this GPU (in percent)
                        "vram_used": 1.71		// Total VRAM used (in GB) [rounded to nearest tenth digit]
                    },
                    "ram": 
                    {
                        "used": 13.3			// Total Ram used (in GB) [rounded to nearest tenth digit]
                    },
                    "storage": 
                    {
                        "read_speed": 0,	    // Sum of all the current read speed of all storage (in KB)
                        "write_speed": 0	    // Sum of all the current write speed of all storage (in KB)
                    },
                    "network": 
                    {
                        "upload_speed": 2552.8,		// Current upload speed of this network (in KB) [rounded to nearest tenth digit]
                        "download_speed": 1155.1,	// Current download speed of this network (in KB) [rounded to nearest tenth digit]
                        "load": 0,		            // Current load on this network (in percent)
                        "count": 5		            // Number of connection to your computer (including bluetooth)
                    },
                    "motherboard": 
                    {
                        "fans": 		        // List of all the fans speed (in RPM)
                        [   
                            758,
                            645,
                            ...
                        ]
                    },
                    "frame": 
                    {
                        "name": "Chrome",		// Name of the currently selected window
                        "timedeltas": 			// List of time differences between each frame, up to 1000 array items, good for showing frame consistency
                        [
                            17.66,		        // Time since last frame (in milisecond) [rounded to nearest hundredth digit]
                            ...
                        ],			
                        "framerate": 0			// Current average framerate (in Frames Per Second)
                    },
                    "audio": 
                    {
                        "name": "Speakers (High Definition Audio Device)"	// Name of the currently selected audio output device
                    }
                }
                */
            }

			
            /* OnRapidUpdate() call interval is set when Initalize() is called */
            function OnRapidUpdate(json)
            {
                document.getElementById('rapid_update').innerText = JSON.stringify(json, null, "\t");

                /* The json data that PartZoid Utility will send to the OnRapidUpdate(passed) function
                json = 
                {
                    "audio": 
                    {
                        "volume": 10,	// The curernt volume out of 100 (in percent)
                        "spectrum": 	// List of 64 FFT values, I recommend playing frequency sweep videos on youtube to understand this
                        [	
                            50,	        // The FFT value out of 255
                            ...
                        ]
                    }
                }
                */
            }
        </script>
    </head>
    <body>
        <pre id="start"></pre>
        <pre id="fixed_update"></pre>
        <pre id="rapid_update"></pre>
    </body>
</html>
```

## Step 5. Export Your Theme by Zipping
Before you continue, this is what your folder structure should look like (just make sure '_info.json' and 'index.html' is in your root directory):

![Screenshot 2025-02-03 003130](https://github.com/user-attachments/assets/92fc7590-f8b9-4bdd-9574-51dd908b8ae9)

Now right click on your project folder and select the option where it says "Compress to ZIP":

![98](https://github.com/user-attachments/assets/7b06036f-75ef-4648-9993-9d1418839ef7)

## Step 6. Import your theme to PartZoid Utility

You're done! Now all you have to do is import it:
![Screenshot 2025-02-03 003640](https://github.com/user-attachments/assets/e285e002-5a9f-4c3a-9ae8-d3af42a35286)

