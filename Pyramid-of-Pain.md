# Pyramid of Pain (TryHackMe)
**Completed:** Sept 7, 2025  

## Key Learnings
- The Pyramid of Pain shows how different indicators affect attackers:  
  - **Hash Values** → Easy for attackers to change, little pain.  
  - **IP Addresses** → Still easy to change with proxies/VPNs.  
  - **Domain Names** → Harder, but attackers can register new ones.  
  - **Network/Host Artifacts** → More difficult to modify, costs attackers time.  
  - **Tools** → Even more painful, attackers must switch or rebuild tooling.  
  - **TTPs (Tactics, Techniques, Procedures)** → Hardest to change, core behavior.  

- As a SOC Analyst, the higher up the pyramid you can detect, the more pressure you put on attackers.  
- Focus should not only be on low-level indicators (like IPs), but also on behavioral detections.  

## Reflection
This framework taught me to think beyond just blocking IPs or hashes. Real defense means making life harder for attackers at higher levels of the pyramid.
