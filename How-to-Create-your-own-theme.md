[DEPRECATED: FOR RELEASE 14 & UP, DO NOT USE THE OUTDATED DOCS BELOW, NEW DOCS WILL BE AVAILABLE SOON]

[DEPRECATED: FOR RELEASE 14 & UP, DO NOT USE THE OUTDATED DOCS BELOW, NEW DOCS WILL BE AVAILABLE SOON]

[DEPRECATED: FOR RELEASE 14 & UP, DO NOT USE THE OUTDATED DOCS BELOW, NEW DOCS WILL BE AVAILABLE SOON]

[DEPRECATED: FOR RELEASE 14 & UP, DO NOT USE THE OUTDATED DOCS BELOW, NEW DOCS WILL BE AVAILABLE SOON]

[DEPRECATED: FOR RELEASE 14 & UP, DO NOT USE THE OUTDATED DOCS BELOW, NEW DOCS WILL BE AVAILABLE SOON]

## Sample Theme
This is a sample theme that can be imported directly to PartZoid Utility. You can use this as a reference when creating your own theme:

[Sample.zip](https://github.com/user-attachments/files/15893106/Sample.zip)

## Step 1. Create Blank HTML File

First, create a blank HTML file called 'index.html'.

```html
<html>
    <head></head>
    <body>
        <pre id="start"></pre>
        <pre id="fixed_update"></pre>
        <pre id="rapid_update"></pre>
    </body>
</html>
```

## Step 2. Call The Initialization Function

To receive the data/setting you want from PartZoid Utility, call the Initialize(data) function along with the data object.

I recommend you calling that in the window.onload event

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
        <pre id="fixed_update"></pre>
        <pre id="rapid_update"></pre>
    </body>
</html>
```

## Step 3. Use the Data!

To use the data, you'll need to create a function called Start(obj) and Update(obj). Both will receive different data.

- Start(json) function will be called by PartZoid Utility and it will return data that won't change such as the CPU Name

- Update(json) function will return data that regularly change. Ie. CPU Watt Usage

- Rapid(json) function will return data that changes really quickly. Ie. audio spectrum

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
                document.body.innerText = JSON.stringify(json, null, "\t");
				
                /* The json data that will be passed in the OnStart(json) function
                json = 
                {
		    "cpu": 
		    {
		        "manufacturer": "Intel",	// Company that made the CPU | ie. AMD, Intel
		        "family": "Core i5",		// Family of the CPU | ie. Core i5, Ryzen 9
		        "model": "12600k",	        // Model of the CPU | ie. 12600k, R5 5600X
		    },
		    "gpu": 
		    {
		        "manufacturer": "NVIDIA",	// Company that made the GPU | ie. NVIDIA, AMD
		        "family": "RTX",		// Family of the GPU | ie. RTX, RX
		        "model": "4060 TI",		// Model of the GPU | ie. 3060 TI, 7900 XTX
		        "vram_total": 16		// The total amount of VRAM on this GPU (in GB)
		    },
		    "ram": 
		    {
		        "capacity": 32,			// The total amount of RAM in the system (in GB)
			"formfactor": "DIMM",	        // Formfactor of the ram | ie. DIMM, SODIMM
			"type": "DDR4",			// Type of the ram | ie. DDR4, DDR5
			"speed": 2667,			// Speed the ram is running (in MHz)
			"count": 4		        // Number of RAM modules
		    },
		    "storage": 
		    {
			"capacity": 41,			// The total amount of storage space (in TB)
			"count": 4		        // The number of storage drives
		    },
		    "motherboard": 
		    {
		        "manufacturer": "ASRock",       // Company that made the motherboard | ie. ASUS, Gigabyte 
			"model": "B560 Steel Legend"	// Model of the motherboard
		    },
		    "os": 
		    {
			"build_number": "22621",	        // Build number of the operating system
			"edition": "Windows 11 Pro",		// Edition of operating system | ie. Windows 11 Home
			"boot": 1685994091		        // Time when the operating system booted up (in Unix second)
                    }
                }
                */
            }


            /* OnFixedUpdate() will be called once per second by PartZoid Utility */
            function OnFixedUpdate(json)
            {
                document.getElementById('update').innerText = JSON.stringify(json, null, "\t");

		/* The json data that will be passed in the OnFixedUpdate(json) function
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
		        "read_speed": 0,	// Sum of all the current read speed of all storage (in KB)
		        "write_speed": 0	// Sum of all the current write speed of all storage (in KB)
		    },
		    "network": 
		    {
		        "upload_speed": 2552.8,		// Current upload speed of this network (in KB) [rounded to nearest tenth digit]
		        "download_speed": 1155.1,	// Current download speed of this network (in KB) [rounded to nearest tenth digit]
		        "load": 0,		        // Current load on this network (in percent)
		        "count": 5		        // Number of connection to your computer (including bluetooth)
		    },
		    "motherboard": 
		    {
		        "fans": 		        // List of all fans connected to this motherboard
		        [				
		            {
			        "rpm": 758,		// How fast this fan is spinning (in RPM)
			        "load": 44		// The load on this fan (in percent)
			    },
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

                /* The json data that will be passed in the OnRapidUpdate(passed) function
                json = 
		{
                    "audio": 
		    {
		        "volume": 10,	// The curernt volume out of 100 (in percent)
		        "spectrum": 	// List of 64 FFT values, I reccommend playing frequency sweep videos on youtube to understand this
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

## Step 4. Create info.json

And finally create an 'info.json' file that includes basic information about your theme.

```html
{
    "title": "Generic",             // Title for the theme
    "author": "PartZoid",           // Author for this theme
    "project_link": "https://...",  // URL to the project page
    "version": 1.0,                 // The version for this theme
    "description": ""		    // The description for this theme (256 character limit)
}
```

## Step 5. Zipping your theme for import

Before you continue, this is what your folder structure should look like:

![Screenshot 2024-06-17 174814](https://github.com/PartZoid/PartZoidUtility/assets/136924896/681e2d1b-cc43-42bd-aab0-06f98fdb040e)

Now right click on your project folder and select the option where it says "Compress to ZIP":

![Screenshot 2024-06-17 174946](https://github.com/PartZoid/PartZoidUtility/assets/136924896/518f4a24-a6af-4c94-858a-89733a713714)

## Step 6. Import your theme to PartZoid Utility

You're done! Now all you have to do is import it:

![Screenshot 2024-06-17 175503](https://github.com/PartZoid/PartZoidUtility/assets/136924896/37669b7e-8341-4be9-8df3-566ad99d970c)
