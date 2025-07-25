# Roadmap / TODO / Technical Debt

-   Add more realistic threats to the `custom_threats.py` module.
-   Improve threat generation to specifically account for special boundaries like DMZ and Gateway, and the components within them.
-   Enhance MITRE ATT&CK mapping in `mitre_mapping_module.py` to include more techniques per threat where applicable.
-   **Automated and Enriched Mitigation Suggestions**: Propose mitigations based on recognized frameworks (OWASP ASVS, NIST, CIS Controls) for each identified MITRE ATT&CK technique.
-   **Integration with Vulnerability Databases (CVE)**: Link identified MITRE ATT&CK techniques to known CVEs or common vulnerabilities (e.g., OWASP Top 10).
    -   **Step 1: Research CVE Data Sources**: Identify reliable CVE sources (e.g., NVD API) and understand their data formats.
    -   **Step 2: MITRE ATT&CK to CVE Mapping**: Research existing mappings or develop logic to infer potential CVEs from threat descriptions/MITRE techniques.
-   **Advanced Threat Model Validation**: Implement stricter checks for `threatModel_Template/threat_model.md` (syntax, consistency, undefined elements) with clear error messages.
    -   **Step 1: Define Validation Rules**: List comprehensive validation rules for `threatModel_Template/threat_model.md` (e.g., valid element references, unique names, required attributes).
    -   **Step 2: Implement Validation Module**: Create a new module (e.g., `threat_analysis/model_validator.py`) with validation functions.
    -   **Step 3: Integrate into Analysis Flow**: Call validation functions at the beginning of `ThreatModel.process_threats`. Stop analysis and return detailed errors if validation fails.
    -   **Step 4: Clear Error Reporting**: Ensure error messages are explicit, indicating file, line (if possible), and nature of the problem.
-   **Containerization (Optional)**: Use Docker for easy deployment and execution.