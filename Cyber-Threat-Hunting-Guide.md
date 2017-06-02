## Beginning stages of the Cyber Threat Hunting Guide

# Cyber Threat Hunting – PCAS Guide

**I. WHAT IS CYBER THREAT HUNTING?**
Cyber Threat Hunting in its simplest terms, is the process of actively and iteratively searching through networks to find, isolate, and remediate advanced threats that escape existing security solutions. 

**II. WHEN SHOULD YOU HUNT?**
Hunting is a manual network defense technique that should be used on a threat, only when current network security tools fail to stop the threat. Hunting should be specifically used for the following:
       * Advanced Persistent Threats (APTs)
       *  Organized Crime
       *  Hacktivists
“An attacker only has to be successful once, but defender has to stop 100% of attacks”

**III. DETERMINE THE GOOD AND THE BAD IN YOUR NETWORK**
Managing a massive network is not easy, but in order to master the hunt, you must know your network inside and out. Knowing your network thoroughly allows you to more readily determine what abnormal traffic looks like when it that passes through. Do you really know your network? Some key questions to test the knowledge of your network are below:
1.	How many devices do you have on your agency and enterprise networks?
	Can you name them with IP address, basic function and applications running?
	How many devices connect via wireless access points?
	What do you do when you discover an unknown connection or app running?
	Who reports when operational systems go down? How? To whom?
2.	Do you have an accurate network diagram showing all infrastructure connectivity?
	What systems/functions are permitted to communicate with other systems?
	Where is your policy? Do you train employees to follow policies and procedures?
	Is your policy enforced? How?
	How do you authorize and manage exceptions to policy?
3.	How do know when someone (or something) gains unauthorized access to data?
	What data is most sensitive and how is it protected?
	How do you manage identities and provision access across disparate networks?
	Who is looking at the logs, monitoring traffic and managing security alarms?
	What processes/procedures explain how to declare that a security incident has occurred and needs investigation? Who owns these functions (name a person)? 
	Can you account for 100 percent of the network traffic? If not, how do you resolve the traffic not accounted for? 
It is crucial to know all the ins and outs of your network. Knowing what’s normal will allow you to easily spot the abnormalities.

**IV. STREAMLINE THE HUNT USING THE CYBER THREAT HUNTING LOOP**
The Cyber Threat Hunting Loop simplifies the hunting process employing only necessary resources. This loop eliminates redundancy, consumes only appropriate resources, and improves network defense by implementing machine learning from prior attacks. This type of learning is critical, and creates a security environment with continuous improvement.

* **HYPOTHESIZE** -
Start the hunt by generating a hypothesis about where certain activity may be located within your environment. For advanced levels, it may be useful to automate hypotheses by generating risk algorithms based on Kill Chain behavioral analytics.

* **INVESTIGATE** -
Once a hypotheses are formed, they need to be investigated using various tools and technique, specifically Linked Data Analysis and visualizations. Tools that are effective will leverage raw and linked data analysis techniques to discover where threats lie in the network.

* **DISCOVER** -
Activities that remain unexplained are investigated further in order to discover the APTs origin and used techniques. Consultation with experts on the various systems involved may be needed.

* **RESPOND** -
After total extent of an attack is known, in order to remediate the attack a response is necessary. General principles to follow are:
	Remove the malware and restore all altered/removed files to original state 
	Update configurations, permissions, and software versions for prevention
	Apply security patches to prevent similar attacks

* **IMPROVE** -
Once the attack has been remediated, it is imperative that network defenses are improved. Updates are vital so that similar, future attacks require greater effort on the part of the attackers. Revising your defenses include automating systems to look for what was discovered. The range of activities may include: 
    1. New or updated firewall rules, IPS rules, and alerts in your SIEM system
    2. Improved incident response procedures
    3. Updates to infrastructure, application, or security architecture
    4. Changes in application development, testing, QA or QC tools and processes
    5. New alerting rules in Cb Response or similar endpoint detection and response tools

This aspect of the loop is critical. The investment in fancy threat hunting tools and spectacular personnel is mostly wasted if there is no feedback loop in place to highlight lessons learned and defense updates.

**V. TEN EFFECTIVE TIPS FOR THREAT HUNTING**
1.	Know your environment 
2.	Think like an attacker
3.	OODA Mindset
4.	Devote sufficient resources to the Hunt
5.	Deploy Endpoint Intel across the Enterprise
6.	Supplement Endpoint Intel with Network Intel
7.	Collaborate across the IT environment
8.	Identify the latest attack trends
9.	Keep track of all hunts
10.	Hone in security skills

**VI. REFERENCES **
   * APACHE SPOT
       [1] [Apache Spot Documentation](http://spot.incubator.apache.org/doc/) 
       [2] [Apache Spot Demo](https://www.youtube.com/watch?v=8c_Z1G-MyZM)
       [3] [Apache Spot Technical Overview](https://github.com/Open-Network-Insight/open-network-insight/wiki/Apache-Spot-Technical-Overview)
   * HUNTING INSIDERS, HACKTIVISTS, APTs, AND THE UNDEFINED 
       * Hacktivists
           * [Profiling the Hacker](https://www.sans.org/reading-room/whitepapers/hackers/profiling-hackers-33864)
           * [Tracking Down the Hacker](http://theconversation.com/hunting-hackers-an-ethical-hacker-explains-how-to-track-down-the-bad-guys-70927)
        * [Insiders](https://www.sans.org/reading-room/whitepapers/analyst/action-insider-threat-37322)
	* [APTs](https://www.sans.org/reading-room/whitepapers/detection/home-field-advantage-indicators-compromise-hunt-down-advanced-persistent-threat-35462)
	* [Undefined](https://www.rsaconference.com/writable/presentations/file_upload/anf-w04_hunting-the-undefined-threat-advanced-analytics-_-visualization.pdf)

    * HUNTING TECHNIQUES
       * [Effective Threat Hunting](https://www.sans.org/reading-room/whitepapers/analyst/who-what-where-when-effective-threat-hunting-36785)
       * [Intelligence Driven Threat Detection Response](https://www.rsa.com/content/dam/rsa/PDF/h1304-intelligence-driven-threat-detection-response-wp.pdf)
       * [Automating the Hunt](https://www.sans.org/reading-room/whitepapers/analyst/automating-hunt-hidden-threats-36282)


