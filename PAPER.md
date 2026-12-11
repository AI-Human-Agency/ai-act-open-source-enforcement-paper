# Enforcing the EU AI Act’s Open-Source Provisions Within and Beyond the Union

**A legislative analysis**

**Antoine Cerqueira Da Costa**
The Law of Transnational Governance · EUI School of Transnational Governance · 22 March 2026
2,095 words (excluding footnotes) · [PDF version](paper/cerqueira-da-costa-2026-ai-act-open-source-enforcement.pdf)

> **Legal research question:** *How does the European Union intend to enforce compliance with the legal requirements for ‘free and open-source licenses’ under the AI Act, both within the Union and in extraterritorial applications?*

---

## Introduction

From its inception, Artificial Intelligence (“AI”) has largely been thought as a proprietary technology. ChatGPT, the large language model that brought AI into mainstream public consciousness, was a proprietary product of OpenAI: a closed-source AI model (“CSS-AI”). This trajectory has shifted rapidly as open-source AI (“OSS-AI”) models have been closing the performance gap[^1].

In Europe, the AI Act (“AIA”) recognises the open aspect of AI, recalling the value of *“free and open source licences” (recital 102)*[^2]. While the regulation does not centre around OSS-AI, it introduces several provisions. Together, these provisions form a regulatory regime that operates in parallel to those governing CSS-AI, which remain the primary addressees of the regulation. With singular regulatory obligations and exemptions compared to CSS-AI, while sharing similar implementation pathways, large questions remain about the prospect of enforcement against AIA OSS-AI providers. Comprising both community projects and large-firm initiatives, operating both inside and outside EU jurisdiction, significant questions remain about the EU’s capacity to enforce its OSS-AI provisions. Thus, this legal analysis will answer the question:

*How does the European Union intend to enforce compliance with the legal requirements for ‘free and open-source licenses’ under the AI Act, both within the Union and in extraterritorial applications?*

## I. The OSS-AI Regulatory Regime

The AIA was designed during the emergence of LLMs, in a period when OSS-AI was still emerging, and no consensus existed around its definition. This influenced the design of the OSS-AI regulatory regime.

The AIA chose not to provide a single formal definition of OSS-AI, instead outlining two cumulative requirements for an AI to be categorised as OSS-AI within the scope of application of the regulation (Arts 2(12) and 53(2))[^3]; the use of a permissive free and open license (1), and the public disclosure of technical components (2). In line with the AIA’s overall design, the provisions that address OSS-AI operate within a tiered exemption regime that progressively narrows as deployment risk increases. It operates through four layers, each specifying exemptions and regulatory requirements.

The first foundational layer introduces the two requirements which differentiate OSS-AI from CSS-AI. The second layer distinguishes between OSS-AI “systems” and “models” (Art. 53(2))[^4]. OSS-AI systems must comply with the full scope of requirements applicable to CSS-AI systems, while OSS-AI models adhere to the first layer of requirements. The third layer differentiates between types of OSS-AI models, specifically whether they are for “personal” or “commercial” use (Recitals 103–104)[^5]. Personal-use OSS-AI models are fully exempt from the AIA, while commercial deployments must meet the first layer of requirements. The fourth layer details requirements for certain OSS-AI models of commercial use. Among those, OSS-AI models that exceed the 10²⁵ FLOP threshold are considered to pose systemic risk. Their providers must conduct a systematic risk assessment (Arts 51(2) and 55(1))[^6]. Within the OSS-AI regulatory regime, this computing threshold was introduced to distinguish OSS-AI models from large providers from small-scale independent projects and, consequently, to introduce tiered requirements[^7].

## II. OSS-AI Provisions and Their Enforcement Architecture

### A. The layered enforcement of the AIA

The enforcement of OSS-AI provisions of the AIA reflects these layers, each giving way to different enforcement pathways, handled by distinct regulators: national Market Surveillance Authorities (MSAs) (Art. 70(1))[^8] or the AI Office of the European Commission (Art. 64(1))[^9]. Both these regulators are yet to have enforcement power, the AI Office will begin operations in August 2026, while MSAs will start in August 2027 (Arts 101 and 113)[^10]. MSAs handle regulatory enforcement of provisions of OSS-AI systems and commercial OSS-AI models that are not categorised as GPAIs. For the latter, MSAs retain general residual jurisdiction (Arts 70 and 74)[^11], because no dedicated enforcement pathway is provided for these models. For commercial OSS-AI models that qualify as GPAI, whether below or above the 10²⁵ FLOP systemic risk threshold, enforcement falls under the AI Office’s (Art. 88(1))[^12]. The threshold determines the applicable obligation set rather than the identity of the enforcer.

### B. The limitations of the institutional enforcement architecture of OSS-AI provisions

This dual enforcement architecture was designed to mitigate potential limitations of a decentralised body[^13]. Under GDPR, providers engaged in forum shopping among national regulators by leveraging fiscal arguments. Despite the Irish Data Protection Commission’s extensive fine tally, the actual rate of fines levied shows that national fiscal interests in large tech firms hindered the enforcement of the GDPR[^14]. Thus, the AIA needed a mechanism to ensure uniform law enforcement, which was partly achieved by centralising GPAI oversight within the AI Office.

However, despite centralisation, the AI Board’s weaknesses risk replicating the same issues[^15]. Indeed, this advisory body for MSAs lacks the authority to revise or harmonise decisions made by national regulators, potentially limiting consistent enforcement. To this general limitation, a barrier specific to the OSS-AI regime could arise. Because OSS-AI isn’t the core focus of the regulation, regulators don’t necessarily have the capacity for independent assessment. No genuine oversight can be exercised over pre-commercialisation regulatory requirements, which comprise the majority of the compliance checklist. This is particularly acute among MSAs with insufficient and asymmetrical enforcement capacity, hindering the enforcement of provisions of OSS-AI systems and non-GPAI commercial OSS-AI models.

### C. OSS-AI pre-commercialisation requirements

A substantial part of the AIA’s regulatory requirements for OSS-AI consists of pre-commercialisation requirements imposed on providers. These ex-ante requirements vary widely depending on the type of OSS-AI.

For OSS-AI of commercial use, which includes both standard models and GPAIs that meet the below 10²⁵ FLOP threshold, the basic requirement is to disclose the information needed to verify their open-source status: (1) a policy to comply with EU copyright law & (2) the publication of a summary of the training data (Art. 53(1)(c)–(d))[^16]. For GPAIs above the threshold additional pre-requirements are added. Additional testing and documentation must be done to mitigate their systematic risk (Art. 55(1))[^17]. These are (1) adversarial testing before deployment, (2) incident reporting, (3) cybersecurity protection measures, (4) assessment and mitigation measures, and other transparency requirements. Lastly, for OSS-AI systems, “ex-ante” regulatory requirements consist of the full list of a high-risk model treatment. OSS-AI systems receive no exemption and are subject to the full high-risk compliance stack, with the most extensive regulatory requirements (Arts 9–15 and 43)[^18].

Under this regime, compliance and placement, and thus access to certain exemptions, rely on providers’ self-assessment. The provider declares OSS status, asserts a sub-threshold compute figure, etc. Classification rests on provider declarations rather than independent assessment, particularly when certain pre-requirements are not required to be externalised. The regime’s integrity, therefore, rests primarily on the provider’s good faith, and on the commercial and reputational incentives that make compliance attractive. This dynamic mirrors the GDPR’s, suggesting the AIA is likely to have the same weaknesses. Seven years after GDPR entered into force, and despite cumulative fines growing, 74% of EU companies’ data protection professionals believed regulators would find relevant violations in their business if they investigated[^19]. For OSS-AI, the likelihood of regulators identifying violations is even lower. The AI Office and MSAs are not set up to have tools for independent verification[^20]. Meaning that, even if providers have compliant documentation, regulators do not have the means to verify whether the statements are true.

Among OSS-AI providers, partial compliance seems to be the norm. A review of Art. 53(1)[^21] basic requirements reveals that they are frequently unmet. As shown in *Qian’s*[^22] study on Chinese OSS-AI models and GPAIs, 97% of Chinese models use permissive licenses, but only 12% disclose their basic training data. Despite this partial compliance, 88% of these Chinese models are accessible within EU jurisdiction and are thus implicitly considered to be in line with AIA requirements. Similarly, EU and US GPAIs providers engage in “Open-washing”[^23]. These providers pass “open-weight” for OSS, blurring the line with “open-source”, all while hiding training data, and bypassing regulatory requirements. This trend has been particularly attributed to Meta’s strategy through its “Llama Playbook”, but can also be attributed to EU providers such as Mistral AI. Thus, despite not meeting the basic preconditions for OSS-AI, these GPAIs will likely benefit from the OSS-AI exemption regime. This gap raises further questions about compliance and enforcement of pre-commercialisation requirements for more heavily regulated OSS-AI systems, particularly those systems.

Ex-post verification is limited because no institutional actor, neither the AI Office nor MSAs, is positioned or resourced to verify whether OSS-AI models satisfy their claimed classification independently. For blatant violations, such as “Open-washing”, where cement relies on transparency, the first fines may be issued quickly after enforcement begins. However, non-compliance at lower levels, which are more dependent on technological architecture, might be more structural and difficult for regulators to identify.

## III. Extraterritorial Enforcement of OSS-AI Provisions

As for internal enforcement, extraterritorial enforcement remains prospective, as regulators have yet to acquire enforcement powers. Thus, the transnational nature of OSS-AI provisions can only be assessed against the existing track record of EU regulations with a similar enforcement structure. The GDPR provides the best example, as it has proved to be the strongest extraterritorial regulatory instrument[^24], with multiple mechanisms that the AIA lacks (e.g., Adequacy decisions). This means that, where the GDPR’s extraterritorial enforcement fails, the AIA’s enforcement will likely yield similar results.

### A. The Brussels Effect of OSS-AI

The *“market power Europe”* logic has operated through a simple commercial calculation: global firms weigh the cost of compliance against the economic gains of EU market access[^25]. Whether that means access to EU data flows under GDPR, or access to EU consumers in the case of CSS-AI, where market access is commercially valuable, compliance follows.

For CSS-AI, this effect operates through the conditionality of commercial relationships. However, for OSS-AI, this commercial relationship is absent. The provider does not lose revenue if EU consumers do not use its OSS-AI, as it is freely available online. Additionally, OSS-AI providers do not control access to their OSS-AI. Once it is publicly available, the provider cannot formally remove it from the internet or restrict access to it. Meta’s OSS-AI GPAIs exemplify this distinction. Since 2024, Llama 4 multimodal models have not been legally accessible to individuals or companies in the EU. Meta’s license agreements, acceptable use policy, and AI training policy made GDPR compliance impossible[^26]. Meta had no financial gain from expanding it to the EU and so decided not to publish, rather than incur compliance costs or fines. This illustrates the edges of the EU’s market leverage. As a provider with EU establishment, region-locking was the rational economic choice.

This outcome illustrates a failure of the *“Brussels Effect”*. Rather than steering Meta toward compliance with EU regulations across its global activities, EU regulations produced regional exclusion. The EU gained neither compliance nor a globally exported standard, but only restricted access. This partial regulatory victory is even more negligible when considering that EU citizens can trivially circumvent region-locking through VPNs. Regulatory authority produced neither compliance nor control, leaving EU citizens exposed to a model that regulators cannot gate.

### B. Non-EU OSS-AI enforcement

The contrast with non-EU OSS-AI providers without an EU establishment is decisive for understanding the potential structural incapacity of EU regulators to enforce OSS-AI provisions. Firstly, when a provider has no EU assets to seize, no contracts to condition, and no market operations to pressure, the EU has no economic lever through which to steer compliance. Secondly, when the provider derives no revenue from EU market access, because its business model is global weight publication, the commercial incentive is absent. Thirdly, once model weights are publicly released, the provider loses practical control over their distribution, even if formally gated. In such an instance, the EU regulatory authority is ineffective. Such OSS-AI providers are not hypothetical profiles, but concerns particularly Chinese GPAIs (*e.g., DeepSeek, Qwen, and Kimi*).

The failure of EU regulation to have a transnational legal impact has already occurred with similar profiles under the GDPR. The Clearview AI case provides the best illustration[^27]. Despite fines totalling approximately €100 million imposed by five EU regulators, Clearview has refused to pay and delete EU data. The company has essentially ignored regulatory enforcement because it lacks an EU establishment against which penalties can be levied[^28]. The implications extend directly to AI Act OSS-AI enforcement. This transnational enforcement chokepoint will likely be specific to OSS-AI, not a general feature of the AIA.

## IV. Conclusion

This analysis examined OSS-AI enforcement under the AIA. It identified that OSS-AI largely inherited CSS-AI’s regulatory design, while benefiting from substantial exemptions. This architecture was then assessed against the reality that most compliance demands take the form of pre-commercialisation requirements. This design was shown to potentially exacerbate the risk of partial compliance, particularly given the significant technical capacity that oversight demands from EU regulators. Transnationally, a structural limitation was identified in the extraterritorial enforcement of OSS-AI provisions. Specific categories of non-EU OSS-AI providers fall outside the practical enforcement grasp of the regulation.

## References

### Legislation

Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence and amending Regulations (EC) No 300/2008, (EU) No 167/2013, (EU) No 168/2013, (EU) 2018/858, (EU) 2018/1139 and (EU) 2019/2144 and Directives 2014/90/EU, (EU) 2016/797 and (EU) 2020/1828 (Artificial Intelligence Act) [2024] OJ L2024/1689

### Secondary sources

Bradford A, *The Brussels Effect: How the European Union Rules the World* (OUP 2020)

Damro C, ‘Market Power Europe’ (2012) 19 Journal of European Public Policy 682

Emmanouilidou L, ‘How A Shady US AI Company Dodged Fines and Defied Regulators Across Europe’ (Solomon, 2025) <https://wearesolomon.com/mag/format/investigation/clearview-how-a-shady-us-ai-company-dodged-fines-and-defied-regulators-across-europe/> accessed 20 March 2026

European Data Protection Board, ‘Facial Recognition: Italian SA Fines Clearview AI EUR 20 Million’ (EDPB, 2022) <https://www.edpb.europa.eu/news/national-news/2022/facial-recognition-italian-sa-fines-clearview-ai-eur-20-million_en> accessed 20 March 2026

—— ‘Hellenic DPA Fines Clearview AI 20 Million Euros’ (EDPB, 2022) <https://www.edpb.europa.eu/news/national-news/2022/hellenic-dpa-fines-clearview-ai-20-million-euros_en> accessed 20 March 2026

—— ‘The French SA Fines Clearview AI EUR 20 Million’ (EDPB, 2022) <https://edpb.europa.eu/news/national-news/2022/french-sa-fines-clearview-ai-eur-20-million_en> accessed 20 March 2026

Finch WW and Butt M, ‘Gaps in AI-Compliant Complementary Governance Frameworks’ Suitability (for Low-Capacity Actors), and Structural Asymmetries (in the Compliance Ecosystem)—A Systematic Review’ (2025) 5 Journal of Cybersecurity and Privacy 101

Kroet C, ‘Meta Stops EU Roll-out of AI Model Due to Regulatory Concerns’ (Euronews, 2024) <https://www.euronews.com/next/2024/07/18/meta-stops-eu-roll-out-of-ai-model-due-to-regulatory-concerns> accessed 20 March 2026

Law H and Krier S, ‘Open-Source Provisions for Large Models in the AI Act’ (2023) 4 Cambridge Journal of Science and Policy <https://doi.org/10.17863/CAM.100083>

Liesenfeld A and Dingemanse M, ‘Rethinking Open Source Generative AI: Open-Washing and the EU AI Act’ in *Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency (FAccT ’24)* (ACM 2024) <https://doi.org/10.1145/3630106.3659005>

Maslej N and others, *Artificial Intelligence Index Report 2025* (Stanford Institute for Human-Centered Artificial Intelligence 2025)

Meta, ‘Llama 4 Acceptable Use Policy’ (Meta, 2025) <https://github.com/meta-llama/llama-models/blob/main/models/llama4/USE_POLICY.md> accessed 20 March 2026

noyb (European Center for Digital Rights), ‘GDPR: A Culture of Non-Compliance? Numbers of Evidence-Based Enforcement Efforts’ (noyb, 2024) <https://noyb.eu/sites/default/files/2024-01/GDPR_a%20culture%20of%20non-compliance.pdf> accessed 20 March 2026

Novelli C and others, ‘A Robust Governance for the AI Act: AI Office, AI Board, Scientific Panel, and National Authorities’ (2025) 16 European Journal of Risk Regulation 566

Qian J, ‘Strategic Permissiveness: How Chinese Firms’ Open-Source AI Licensing Reshapes Global Governance’ (East Asian Institute, National University of Singapore 2025)

Simmons & Simmons, ‘Ireland’s Balance between Big Tech and Data Privacy’ (Simmons & Simmons, 2021) <https://www.simmons-simmons.com/en/publications/ckucpnrme21dy0a42mwuhhhae/ireland-s-balance-between-big-tech-and-data-privacy> accessed 20 March 2026

---

[^1]: Nestor Maslej and others, *Artificial Intelligence Index Report 2025* (Stanford Institute for Human-Centered Artificial Intelligence 2025).
[^2]: Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act) [2024] OJ L2024/1689 (AI Act), recital 102.
[^3]: ibid arts 2(12) and 53(2).
[^4]: ibid art 53(2).
[^5]: ibid recitals 103–104.
[^6]: ibid arts 51(2) and 55(1).
[^7]: ibid recital 111; on capability- and risk-based tiering for open-source models, see Harry Law and Sébastien Krier, ‘Open-Source Provisions for Large Models in the AI Act’ (2023) 4 Cambridge Journal of Science and Policy <https://doi.org/10.17863/CAM.100083>.
[^8]: AI Act (n 2), art 70(1).
[^9]: ibid art 64(1).
[^10]: ibid arts 101 and 113.
[^11]: ibid arts 70 and 74.
[^12]: ibid art 88(1).
[^13]: Claudio Novelli and others, ‘A Robust Governance for the AI Act: AI Office, AI Board, Scientific Panel, and National Authorities’ (2025) 16 European Journal of Risk Regulation 566.
[^14]: Simmons & Simmons, ‘Ireland’s Balance between Big Tech and Data Privacy’ (Simmons & Simmons, 2021) <https://www.simmons-simmons.com/en/publications/ckucpnrme21dy0a42mwuhhhae/ireland-s-balance-between-big-tech-and-data-privacy> accessed 20 March 2026.
[^15]: Novelli and others (n 13).
[^16]: AI Act (n 2), art 53(1)(c)–(d).
[^17]: ibid art 55(1).
[^18]: ibid arts 9–15 and 43.
[^19]: noyb (European Center for Digital Rights), ‘GDPR: A Culture of Non-Compliance? Numbers of Evidence-Based Enforcement Efforts’ (noyb, 2024) <https://noyb.eu/sites/default/files/2024-01/GDPR_a%20culture%20of%20non-compliance.pdf> accessed 20 March 2026.
[^20]: William Walter Finch and Marya Butt, ‘Gaps in AI-Compliant Complementary Governance Frameworks’ Suitability (for Low-Capacity Actors), and Structural Asymmetries (in the Compliance Ecosystem)—A Systematic Review’ (2025) 5 Journal of Cybersecurity and Privacy 101.
[^21]: AI Act (n 2), art 53(1).
[^22]: Jiwei Qian, ‘Strategic Permissiveness: How Chinese Firms’ Open-Source AI Licensing Reshapes Global Governance’ (East Asian Institute, National University of Singapore 2025).
[^23]: Andreas Liesenfeld and Mark Dingemanse, ‘Rethinking Open Source Generative AI: Open-Washing and the EU AI Act’ in *Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency (FAccT ’24)* (ACM 2024) <https://doi.org/10.1145/3630106.3659005>.
[^24]: Anu Bradford, *The Brussels Effect: How the European Union Rules the World* (OUP 2020).
[^25]: Chad Damro, ‘Market Power Europe’ (2012) 19 Journal of European Public Policy 682.
[^26]: Cynthia Kroet, ‘Meta Stops EU Roll-out of AI Model Due to Regulatory Concerns’ (Euronews, 2024) <https://www.euronews.com/next/2024/07/18/meta-stops-eu-roll-out-of-ai-model-due-to-regulatory-concerns> accessed 20 March 2026; Meta, ‘Llama 4 Acceptable Use Policy’ (Meta, 2025) <https://github.com/meta-llama/llama-models/blob/main/models/llama4/USE_POLICY.md> accessed 20 March 2026.
[^27]: European Data Protection Board, ‘Hellenic DPA Fines Clearview AI 20 Million Euros’ (EDPB, 2022) <https://www.edpb.europa.eu/news/national-news/2022/hellenic-dpa-fines-clearview-ai-20-million-euros_en> accessed 20 March 2026; European Data Protection Board, ‘The French SA Fines Clearview AI EUR 20 Million’ (EDPB, 2022) <https://edpb.europa.eu/news/national-news/2022/french-sa-fines-clearview-ai-eur-20-million_en> accessed 20 March 2026; European Data Protection Board, ‘Facial Recognition: Italian SA Fines Clearview AI EUR 20 Million’ (EDPB, 2022) <https://www.edpb.europa.eu/news/national-news/2022/facial-recognition-italian-sa-fines-clearview-ai-eur-20-million_en> accessed 20 March 2026.
[^28]: Lydia Emmanouilidou, ‘How A Shady US AI Company Dodged Fines and Defied Regulators Across Europe’ (Solomon, 2025) <https://wearesolomon.com/mag/format/investigation/clearview-how-a-shady-us-ai-company-dodged-fines-and-defied-regulators-across-europe/> accessed 20 March 2026.
