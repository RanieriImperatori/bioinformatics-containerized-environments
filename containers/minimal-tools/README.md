# Minimal Bioinformatics Containers

Este diretório reúne **imagens minimalistas**, cada uma contendo apenas uma ferramenta bioinformática específica e suas dependências runtime.

Essa abordagem segue boas práticas de infraestrutura e é recomendada para:

- ambientes de produção  
- pipelines Nextflow / WDL  
- clusters HPC  
- execução em nuvem 
- plataformas de análise que exigem segurança e reprodutibilidade

---

# Por que containers individuais?

## ✔ Segurança
Menos dependências -> menor superfície de ataque.

## ✔ Portabilidade
Cada ferramenta é versionada isoladamente.

## ✔ Imagens muito menores
A maioria das imagens fica entre **15 e 80 MB**, com exceção do FastQC (que exige Perl).

## ✔ Escalabilidade
O orchestrador baixa apenas o container da etapa que será executada.


