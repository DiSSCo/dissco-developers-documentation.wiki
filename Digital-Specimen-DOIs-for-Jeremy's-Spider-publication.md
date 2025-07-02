## Update July 2, 2024

The following specimens have been moved to the production DiSSCo environment. The relevant DOIs now direct to the specimens in the production environment. The data has been updated to OpenDS 0.4 and the FDO profiles have updated to the 1.0 schema. 

## Background

For the BiCIKL project, we added 24 digital specimens manually to the acceptance environment (https://sandbox.dissco.tech) so that these can get a DOI and be cited with their Digital Specimen DOI in a publication made by Jeremy Miller. These represent spider specimens from Naturalis Biodversity Center and the Manchester Museum (University of Manchester).

These digital specimens have been created based on this file:
https://docs.google.com/spreadsheets/d/1BmFMikOzYY-PHI8psmxSHUjRwtdu5EhC/edit?usp=sharing&ouid=105809641503689628806&rtpof=true&sd=true
This specimen data was entered from labels of specimens on loan and not part of a published Darwin Core Archive (DWCA) nor had a globally unique physical specimen identifier. We therefore created a normalised, globally unique physical specimen identifier by adding a suffix to the catalog/accession numbers on the labels. We assumed that these were the numbers starting with 'CM ' for the specimens from Manchester. For the Naturalis specimens the numbers starting with 'RMNH.ARA.' were used. For the suffix We used a Handle (PID) we created as reference for manual ingestion for the DiSSCo Sandbox environment: `SANDBOX/NEQ-EVW-69Y`.

Remark: if specimen data for these specimens in the future is ingested through a DWCA then it will create duplicates as these will either have global physical specimen identifiers or have a suffix for the source system which will be different from the suffix used here for manual ingestion. Since that will create a different globally unique physical specimen identifier, it will get a new DOI.

For now, we assume that this data will only be added to the acceptance environment.

When the specimens are added (from a DWCA) to the production environment we aim to update the DOIs so that they point to the correct digital specimen in the production environment.
The newly generated duplicate DOIs on production will be tombstoned so that we don't have two DOIs for the same digital specimen.

## DOIs
* https://doi.org/10.3535/M42-Z4P-DRD
* https://doi.org/10.3535/1CE-SXA-2BC
* https://doi.org/10.3535/SVV-BR5-KGE
* https://doi.org/10.3535/3NW-1BX-8BK
* https://doi.org/10.3535/7WH-VHP-M1K
* https://doi.org/10.3535/B59-03B-FWV
* https://doi.org/10.3535/C69-M7K-VWC
* https://doi.org/10.3535/6H9-R1R-330
* https://doi.org/10.3535/85R-G3E-4M0
* https://doi.org/10.3535/FEE-JQY-GA4
* https://doi.org/10.3535/0RA-FVV-2DL
* https://doi.org/10.3535/Z2J-WMP-FDH
* https://doi.org/10.3535/SGZ-EFZ-VRK
* https://doi.org/10.3535/67X-9R9-YCM
* https://doi.org/10.3535/MDR-6FG-49E
* https://doi.org/10.3535/WL8-0R1-42B
* https://doi.org/10.3535/5SG-PLB-MHT
* https://doi.org/10.3535/SZV-FJV-MRM
* https://doi.org/10.3535/5MR-J6N-26M
* https://doi.org/10.3535/Q6C-91C-BS5
* https://doi.org/10.3535/VYQ-YW1-AGE
* https://doi.org/10.3535/G0G-G7D-N5J
* https://doi.org/10.3535/PER-LNE-HEW
* https://doi.org/10.3535/HS2-8W8-F23