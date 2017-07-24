<p align="center">
   <a href="https://sqrrl.com/media/Target-Hunt-Disrupt-e1442253722176.png">
     <img src="https://sqrrl.com/media/Target-Hunt-Disrupt-e1442253722176.png" width=500 />
   </a>
</p>

## **What is Cyber Threat Hunting?**

Cyber Threat Hunting is the process of actively and iteratively searching through networks to find, isolate, and remediate advanced threats that escape existing security solutions.

## **When should you hunt?**

Hunting is a manual network defense technique that should only be used when current network security tools fail to stop a threat. A few examples include Advanced Persistent Threats (APTs), organized crime, and hacktivism.

## **Evaluate your network**

Managing a massive network is not easy, but in order to master the hunt you must know your network inside and out. Knowing your network thoroughly allows you to more readily determine abnormal traffic as it passes through the network. Some key questions to test the knowledge of your network are:

1. How many devices do you have on your agency and enterprise networks?
   * Can you name them with IP address, basic function and applications running?
   * How many devices connect via wireless access points?
   * What do you do when you discover an unknown connection or app running?
   * Who reports when operational systems go down? How? To whom?

2. Do you have an accurate network diagram showing all infrastructure connectivity?
   * What systems/functions are permitted to communicate with other systems?
   * Where is your policy? Do you train employees to follow policies and procedures?
   * Is your policy enforced? How?
   * How do you authorize and manage exceptions to policy?

3. How do know when someone (or something) gains unauthorized access to data?
   * What data is most sensitive and how is it protected?
   * How do you manage identities and provision access across disparate networks?
   * Who is looking at the logs, monitoring traffic and managing security alarms?
   * What processes/procedures explain how to declare that a security incident has occurred and needs 
   investigation?  
   * Who owns these functions (name a person)? 
   * Can you account for 100 percent of the network traffic? If not, how do you resolve the traffic not accounted for? 
    
**Knowing what’s normal will allow you to easily spot the abnormalities!**

## **Streamline the hunt using the Cyber Threat Hunting Loop**

The Cyber Threat Hunting Loop simplifies the hunting process employing only necessary resources. This loop eliminates redundancy, consumes only appropriate resources, and improves network defense by implementing machine learning from prior attacks. This type of learning is critical and creates a security environment with continuous improvement.

<p align="center">
  <img src="https://26qghe4b17vee13fi2ppyish-wpengine.netdna-ssl.com/media/HuntingLoopBlack-898x1024.png" width=250>
</p>

* **HYPOTHESIZE** -
Start the hunt by generating a hypothesis about where certain activity may be located within your environment. For advanced levels, it may be useful to automate hypotheses by generating risk algorithms based on Kill Chain behavioral analytics.

* **INVESTIGATE** -
Once a hypothesis is formed, they need to be investigated using various tools and techniques, specifically Linked Data Analysis and visualizations. Tools that are effective will leverage raw and linked data analysis techniques to discover where threats lie in the network.

* **DISCOVER** -
Activities that remain unexplained are investigated further in order to discover the APTs origin and used techniques. Consultation with experts on the various systems involved may be needed.

* **IMPROVE** -
Once the attack has been remediated, it is imperative that network defenses are improved. Updates are vital so that similar, future attacks require greater effort on the part of the attackers. Revising your defenses include automating systems to look for what was discovered. Some examples may include new or updated firewall rules, IPS rules and alerts in your SIEM system, improved incident response procedures, updates to infrastructure, application, or security architecture, etc.

* **RESPOND** -
After total extent of an attack is known, in order to remediate the attack a response is necessary. General principles to follow are: Remove the malware and restore all altered/removed files to original state, update configurations, permissions, and software versions for prevention, and apply security patches to prevent similar attacks.

## What is the Cyber Kill Chain?

Developed by Lockheed Martin, the Cyber Kill Chain framework is used to identify and prevent cyber intrusions. The model identifies what the adversaries must complete in order to achieve their objective. The seven steps of the kill chain enhance visibility into an attack and enrich an analyst’s understanding of an adversary’s tactics, techniques and procedures.

<p align="center">
  <img src="https://sqrrl.com/media/Sqrrl-Kill-Chain-Stylized.png" width=650>
</p>

## **Ten effective tips for Threat Hunting**

 1.	Know your environment 
 2.	Think like an attacker
 3.	OODA (Observe, Orient, Decide, and Act)  Mindset
 4.	Devote sufficient resources to the Hunt
 5.	Deploy Endpoint Intel across the Enterprise
 6.	Supplement Endpoint Intel with Network Intel
 7.	Collaborate across the IT environment
 8.	Identify the latest attack trends
 9.	Keep track of all hunts
 10.	Hone in security skills

## **References**

   * Apache Spot
       * [Apache Spot Documentation](http://spot.incubator.apache.org/doc/) 
       * [Apache Spot Demo](https://www.youtube.com/watch?v=8c_Z1G-MyZM)
       * [Apache Spot Technical Overview](https://github.com/Open-Network-Insight/open-network-insight/wiki/Apache-Spot-Technical-Overview)
   * Hunting Insiders, Hacktivists, APTs, and the undefined 
       * Hacktivists
           * [Profiling the Hacker](https://www.sans.org/reading-room/whitepapers/hackers/profiling-hackers-33864)
           * [Tracking Down the Hacker](http://theconversation.com/hunting-hackers-an-ethical-hacker-explains-how-to-track-down-the-bad-guys-70927)
        * [Insiders](https://www.sans.org/reading-room/whitepapers/analyst/action-insider-threat-37322)
        * [APTs](https://www.sans.org/reading-room/whitepapers/detection/home-field-advantage-indicators-compromise-hunt-down-advanced-persistent-threat-35462)
        * [Undefined](https://www.rsaconference.com/writable/presentations/file_upload/anf-w04_hunting-the-undefined-threat-advanced-analytics-_-visualization.pdf)

    * Hunting Techniques
       * [Effective Threat Hunting](https://www.sans.org/reading-room/whitepapers/analyst/who-what-where-when-effective-threat-hunting-36785)
       * [Intelligence Driven Threat Detection Response](https://www.rsa.com/content/dam/rsa/PDF/h1304-intelligence-driven-threat-detection-response-wp.pdf)
       * [Automating the Hunt](https://www.sans.org/reading-room/whitepapers/analyst/automating-hunt-hidden-threats-36282)


## References
www.sqrrl.com 
www.lockheedmartin.com

## References
https://devcentral.f5.com/articles/ssl-profiles-part-8-client-authentication 
https://blog.malwarebytes.com/cybercrime/2017/05/how-did-wannacry-ransomworm-spread/
https://www.webpagefx.com