# Olá, eu sou o Willian.

**Tecnólogo em Segurança da Informação** pela **Fatec Americana Ministro Ralph Biasi**. <br/>Minha área de atuação concentra-se na interseção entre **segurança cibernética, governança de dados e Inteligência Artificial Generativa (GenAI)**, com ênfase no mapeamento de riscos emergentes e adequação a *frameworks* de conformidade.

---

### 🛠️ Pesquisa e Desenvolvimento Independente
Os repositórios hospedados neste perfil reúnem iniciativas de pesquisa independente e experimentação tecnológica, desenvolvidas em âmbito pessoal e desvinculadas de atividades, projetos ou ativos de propriedade intelectual corporativa. Nesse ambiente, exploro a aplicação de *frameworks* de conformidade técnica e governança de modelos fundacionais (LLM), bem como o desenvolvimento de sistemas de IA agêntica, com foco nas seguintes verticais:

- **Inventário e Cadeia de Suprimentos (OWASP CycloneDX):** Modelagem e rastreabilidade de artefatos multidomínio (SBOM, HBOM, ML-BOM etc.) para auditoria estática e visibilidade da *AI Supply Chain*.
- **Conteinerização e Reprodutibilidade:** Empacotamento e orquestração de serviços e *pipelines* com Docker e Docker Compose, provendo isolamento, portabilidade e ambientes reproduzíveis.
- **Criptografia Pós-Quântica (PQC):** Uso de assinatura digital **ML-DSA** (padronizada pelo **NIST** no **FIPS 204**, derivada de *CRYSTALS-Dilithium*) para integridade, autenticidade e verificação de artefatos de auditoria, com desenho extensível para coassinatura ou atestado por terceira parte — complementado por suporte conceitual/modular a **ML-KEM** (**FIPS 203**, derivada de *CRYSTALS-Kyber*) no encapsulamento de chaves.
- **IA Soberana e Execução Local:** Avaliação de modelos *open-weights* em infraestrutura local e restrita (incluindo roteamento adaptativo para GPUs de baixa VRAM), priorizando soberania de dados e redução de dependências externas.
- **Modelos em Nuvem e Arquiteturas Híbridas:** Uso de APIs de LLMs em nuvem (isoladas ou combinadas a execuções locais para roteamento, contingência e *benchmarking*), com foco em governança, fronteiras de dados e controle de acesso.
---



## 🔬 Projetos em Destaque

**[BOMSenso](https://github.com/williansdb/bomsenso)** · *Framework* Experimental (PoC)

*Framework* experimental para **governança técnica, rastreabilidade e atestação de segurança em sistemas de IA**. Executado em uma arquitetura com **Docker Compose e dois contêineres**, `Ollama` e `Jupyter`, implementa um **comitê multiagente** para análise de artefatos gerados pelas ferramentas da **OWASP**, *CycloneDX Generator* (`cdxgen 13.0.1`) e `dep-scan 6.3.0`, abrangendo `AIBOM`, `CBOM`, `HBOM`, `OBOM`, `SaaSBOM` e `SBOM`, além da geração e análise de **Vulnerability Disclosure Reports (VDR)**.

A indexação semântica é realizada com **LazyGraphRAG** e a orquestração com o ecossistema **LangChain**. A cadeia de custódia dos inventários é complementada por **atestação criptográfica pós-quântica com ML-DSA (FIPS 204)**, utilizando `liboqs 0.16.0`.



**[Rastreabilidade Operacional em Modelos Fundacionais Open-Weights](https://github.com/williansdb/tcc_ai_governance_llms) · TCC / Pesquisa**

Pesquisa focada na integração estrutural de BOMs multicamadas (`SBOM`, `ML-BOM` e `HBOM`), `VEX` e telemetria de inferência. Propõe um modelo de custódia de metadados chancelado por criptografia pós-quântica (`ML-DSA-65` via `liboqs 0.15.0`) para viabilizar auditorias técnicas e rastreabilidade na cadeia de suprimentos de IA.

---
### 💻 Stack Técnica

- **Python:** Automação de processos de segurança e auditoria, processamento de *logs* estruturados e desenvolvimento de *scripts* para experimentação. Uso de *Jupyter Notebooks* na implementação e documentação de Provas de Conceito (PoC).
- **Linux (Debian/Ubuntu):** Administração de sistemas, automação operacional e aplicação de políticas de *hardening*.
- **Infraestrutura e Redes:** Segmentação de tráfego e implementação de *firewalls* com *nftables*; instrumentação de telemetria e monitoramento contínuo com *Jaeger, Prometheus, Zabbix e Grafana*.
- **Segurança de Software & *Supply Chain***: Geração e análise de SBOMs com OWASP *CycloneDX* (*cdxgen*) e OWASP *dep-scan*; identificação, classificação e rastreabilidade de vulnerabilidades por meio de CVE (Common Vulnerabilities and Exposures) e CWE (Common Weakness Enumeration).
- **Segurança de IA:** Análise de superfície de ataque e modelagem de ameaças com referência aos *frameworks* MITRE ATLAS™, OWASP Top 10 *for* LLMs e OWASP Top 10 *for Agentic Applications*.

--->

### 📫 Contato
- **Pessoal:** wst.brito@gmail.com
- **LinkedIn:** [linkedin.com/in/willian-brito](https://www.linkedin.com/in/willian-brito/)
- **Lattes:** [Currículo Lattes](http://lattes.cnpq.br/3765107203567178)
- **ORCID iD:** [orcid.org/0009-0005-2035-1056](https://orcid.org/0009-0005-2035-1056)
