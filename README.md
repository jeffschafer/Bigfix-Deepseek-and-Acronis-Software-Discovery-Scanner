# Bigfix Deepseek and Acronis Software Discovery Scanner

A read-only BigFix Analysis that finds local evidence of Acronis and DeepSeek software. It provides 12 daily properties. Each starts with its vendor name and returns `NO MATCH` or one full registry, filesystem, or inventory location per value. The Analysis includes no Actions.

## Federal removal directives

These U.S. Department of Homeland Security orders under the Federal Acquisition Supply Chain Security Act apply to federal civilian executive branch systems and procurements.

- **DeepSeek.** The order excludes DeepSeek and affiliate information technology products and services from covered procurements. It requires removal of DeepSeek and affiliate products and third-party products or services developed using DeepSeek implementations. [Federal Register notice, October 20, 2026](https://www.federalregister.gov/documents/2026/10/20/2026-21447/notice-of-order-regarding-exclusion-and-removal-of-deepseek-products-from-federal-civilian-executive) · [Official publication with signed order (PDF)](https://www.govinfo.gov/content/pkg/FR-2026-10-20/pdf/2026-21447.pdf)
- **Acronis.** The order excludes Acronis AG, its affiliates, and covered articles they supply directly or indirectly from covered procurements. It requires removal of covered articles from federal civilian agency IT systems. The notice identifies Acronis, Inc. and Acronis SCS. [Federal Register notice, October 30, 2026](https://www.federalregister.gov/documents/2026/10/30/2026-22215/notice-of-order-regarding-exclusion-and-removal-of-acronis-products-from-federal-civilian-executive) · [Official publication with signed order (PDF)](https://www.govinfo.gov/content/pkg/FR-2026-10-30/pdf/2026-22215.pdf)

## Software detected

These are examples of products that can match the rules. A match requires visible local evidence in the sources the Analysis checks. Coverage varies by product version, platform, installation location, and branding.

### Acronis

| Product or family | Evidence checked |
| --- | --- |
| Acronis True Image and Acronis Cyber Protect Home Office | Branded registrations or other visible software inventory. |
| Acronis Cyber Protect, Acronis Cyber Backup, Acronis Backup, and Acronis Backup & Recovery | Branded inventory, services or known agent files. Linux RPM aliases include `BackupAndRecoveryAgent`, `BackupAndRecoveryBootableComponents`, `snapapi26_modules`, and `snapapi_modules`. |
| Acronis Cyber Backup SCS Hardened Edition | Branded publisher or product records and documented Acronis shell component locations. |
| Acronis Cyber Platform, previously Acronis Cyber Protect Cloud | Local protection agents, including some partner-branded agents that retain shared Acronis component files. Shared files can identify the underlying agent while the reseller and edition require separate verification. |
| Acronis Disk Director and Acronis Snap Deploy | Branded registrations or other visible software inventory. |
| Acronis Files Connect, ExtremeZ-IP, DeviceLock Service, and DeviceLock Enterprise Server | Branded inventory and explicit legacy product names. |
| Seagate DiscWizard, DiscWizard, and Maxtor MaxBlast | Explicit OEM names in supported application inventory. |

### DeepSeek

| Product or family | Evidence checked |
| --- | --- |
| DeepSeek Harness desktop app | Visible Windows registrations and macOS app bundles. DeepSeek-branded third-party clients can also match by name. |
| DeepSeek Harness CLI (`@deepseek-ai/dsh`) | The npm package manifest and CLI entry point in checked global installs and selected npx caches. |
| DeepSeek-R1, R1-Zero, R1-Distill, V2/V2.5, V3/V3.1/V3.2, V4 Flash/Pro, V4.1 Flash, DeepSeek-LLM, and DeepSeek-MoE | Matching artifacts in Ollama, Hugging Face, and LM Studio locations. Detection uses model names, the `deepseek-ai` publisher namespace, or, for supported Hugging Face configs, a DeepSeek architecture declaration. |
| DeepSeek-Coder and Coder-V2, DeepSeekMath, DeepSeek-Prover, DeepSeek-VL/VL2, DeepSeek-OCR/OCR-2, Janus, Janus-Pro, and JanusFlow | The same model-store rules apply. The publisher namespace can match Janus and other models whose names omit DeepSeek. |
| Third-party DeepSeek integrations | Vercel AI SDK (`@ai-sdk/deepseek`), LangChain for JavaScript (`@langchain/deepseek`), and LangChain for Python (`langchain-deepseek`) in checked locations. The client can also report the presence of the `DEEPSEEK_API_KEY` setting name without returning its value. |

## Import and run

1. Download the [BigFix Analysis](DeepSeek%20and%20Acronis%20Product%20Discovery.bes). In the BigFix Console, choose **File → Import**, select the BES file, and choose a custom site with the intended client subscriptions.
2. Open **Analyses → DeepSeek and Acronis Product Discovery**. Check the activation status and activate the Analysis if needed.
3. Open **Results** and check when each computer last reported. For a positive-only fleet view, run [Fleet matches.relevance](Fleet%20matches.relevance) in a BigFix Session Relevance evaluator such as Web Reports QnA.

## Platform coverage

| Platform | Evidence sources |
| --- | --- |
| Windows | Machine and loaded-user uninstall records, relevant AppX keys, service and driver registrations, processes, known Acronis agent files, and common DeepSeek developer and model locations. |
| macOS | Direct application bundles and installer receipts, processes, selected Acronis files, and common DeepSeek developer and model locations. |
| Linux | dpkg or RPM inventory, processes, known Acronis files, and common DeepSeek developer and model locations. |
| AIX/VIOS, Solaris, and HP-UX | Best-effort coverage. The Analysis checks available AIX/VIOS and Solaris package sources and includes process checks for all three. HP-UX native package inventory is outside its coverage. |

`NO MATCH` means that the property found no matching location in its visible sources. Check missing or stale endpoint reports and evaluation errors separately. Registrations, receipts, and cached artifacts may persist after removal. An Ollama manifest, a Hugging Face cache record, or an integration package may exist without the model running. Browser-only usage, remote inference, hidden or relocated stores, guest and container filesystems, and some rebranded or embedded products require other inventory sources. Full evidence paths can include local usernames or registry SIDs. For MDM-only mobile devices, use managed app inventory to look for DeepSeek AI Assistant and Acronis mobile apps.

Windows and Ubuntu native BigFix QnA passed the full Analysis checks. The RPM rules were fixture-tested on RHEL. All 12 property expressions also executed successfully on a managed macOS client and returned no matches. Positive macOS fixture detections and native AIX/VIOS, Solaris, and HP-UX validation are still unverified.
