1. Navigate to the folder where docker-setup.sh is located, right click within the folder and open a terminal window.

2. Enter the following command:

	`$ sudo ./docker-kibana-setup.sh`
<p align="center">
   <a href="https://http://i.imgur.com/zkon0s5.png">
     <img src="http://i.imgur.com/zkon0s5.png" width=500 />
   </a>
</p>
3. Enter the network interface and press enter:

	`wlp3s0 or your interface`
<p align="center">
   <a href="http://i.imgur.com/RHHr9pF.png">
     <img src="http://i.imgur.com/RHHr9pF.png" width=500 />
   </a>
</p>
4. Next, run ls to verify the files have populated within the container. Then, run the following 	command:

	`# ./moloch-setup.sh`
<p align="center">
   <a href="http://i.imgur.com/oOg2vSx.png">
     <img src="http://i.imgur.com/oOg2vSx.png" width=500 />
   </a>
</p>
5. Enter the network interface again:

	`wlp3s0 or your interface`
<p align="center">
   <a href="http://i.imgur.com/Ba5nhkM.png">
     <img src="http://i.imgur.com/Ba5nhkM.png" width=500 />
   </a>
</p>
6. Next the following series of prompts will require the input below:

Install Elasticsearch server locally for demo, must have 			Press enter
at least 3G of memory, NOT recommended for production 
use (yes or no) [no]

Install Elasticsearch server locally for demo, must have 			Press enter
at least 3G of memory, NOT recommended for production 
use (yes or no) [no]

Password to encrypt S2S and other things [no-default]			        Enter a password
<p align="center">
   <a href="http://i.imgur.com/xZKjcRs.png">
     <img src="http://i.imgur.com/xZKjcRs.png" width=500 />
   </a>
</p>
7. Enter the network interface once more:

	`wlp3s0 or your interface`
<p align="center">
   <a href="http://i.imgur.com/P3retXy.png">
     <img src="http://i.imgur.com/P3retXy.png" width=500 />
   </a>
</p>
8. If you do not think the Moloch Capture or Viewer is not running, Run the following commands:

	`systemctl status molochviewer`

	`systemctl status molochcapture`
<p align="center">
   <a href="http://i.imgur.com/dYHvbBW.png">
     <img src="http://i.imgur.com/dYHvbBW.png" width=500 />
   </a>
</p>
9. Lastly, connect to Moloch and Kibana via a browser:

	http://localhost:8005/
	http://localhost:5601/
(Moloch) Enter username and password (admin and admin)
10. Kibana Configuration

10. Check the box "Index contains time-based events"

10. Check the box "Use event times to create index pairing"

10. In the Index pattern interval section, select "hourly"

10. In the Index name or pattern section, input " [Sessions-]YYMMDD "

10. In the Time-field name, select " [fpd] "

10. Click on "Create"
