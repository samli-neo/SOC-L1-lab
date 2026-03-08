# SOC-L1-lab

Hands-on SOC L1 portfolio repo focused on practical blue-team workflows.

## Objectives

- Triage security alerts with a repeatable process
- - Document investigations and evidence clearly
  - - Map findings to MITRE ATT&CK
    - - Produce analyst-ready incident reports
     
      - ## Lab Stack
     
      - - SIEM: ELK, Wazuh
        - - Network telemetry: Zeek, Suricata, Wireshark
          - - Detection content: Sigma, YARA
            - - Analyst workflow: MITRE ATT&CK, IOC enrichment
             
              - ## Repository Structure
             
              - `playbooks/`
              - - Triage checklist
                - - Phishing triage SOP
                  - - Suspicious login triage SOP
                   
                    - `alerts/`
                    - - Sample alert tickets
                      - - Initial context + severity + scope
                       
                        - `investigations/`
                        - - Case notes
                          - - Timelines
                            - - Root cause and impact
                             
                              - `iocs/`
                              - - Domains, IPs, hashes
                                - - Enrichment notes
                                  - - Detection recommendations
                                   
                                    - `reports/`
                                    - - Executive summaries
                                      - - Technical incident reports
                                        - - Lessons learned / prevention actions
                                         
                                          - ## Current Progress
                                         
                                          - - [ ] Playbook baseline
                                            - [ ] - [ ] 3 end-to-end SOC cases
                                            - [ ] - [ ] MITRE mapping for each case
                                            - [ ] - [ ] Final incident report pack
                                           
                                            - [ ] ## Notes
                                           
                                            - [ ] This repository is for educational and portfolio purposes only. No real malicious content is distributed.
