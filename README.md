# Bioinformatics Containerized Environments

Este repositório reúne um conjunto de ambientes containerizados voltados para **execução de pipelines de bioinformática** em plataformas modernas de computação, incluindo HPC, nuvem, workflows reprodutíveis (Nextflow, Snakemake, Cromwell/WDL) e ambientes locais.

O projeto disponibiliza duas abordagens complementares:

---

## 1. Ambiente completo (“All-in-One”)  
`containers/monolithic/`

Uma imagem única que inclui diversas ferramentas bioinformáticas essenciais, instaladas via Homebrew e executadas sobre uma base Debian mínima.  
Esse ambiente facilita uso interativo, treinamento, prototipagem e execução local de workflows.

Ferramentas incluídas:
- **samtools**
- **bcftools**
- **minimap2**
- **bwa**
- **fastqc (CLI)**
- **fastp**
- **vcftools**

Próprio para:
- aulas e workshops  
- desenvolvimento e experimentação  
- análises exploratórias  
- usuários que preferem um ambiente unificado

---

## 2. Ambientes minimalistas individuais (recomendado para produção)  
`containers/minimal-tools/`

Cada ferramenta possui um container próprio, altamente minimalista, baseado em `debian:bookworm-slim` e contendo apenas suas dependências runtime.

Benefícios:
- **Imagens pequenas** (15–80 MB por ferramenta)
- **Menor superfície de vulnerabilidade**
- **Reprodutibilidade** e versionamento por ferramenta
- **Deploy rápido** em clusters e plataformas cloud
- compatibilidade ideal com **Nextflow, Snakemake e WDL**

Ferramentas disponíveis:
| Ferramenta | Tamanho estimado | Observação |
|-----------|------------------|------------|
| minimap2 | 30–50 MB | imagem extremamente leve |
| fastp | 15–25 MB | binário estático |
| bwa | 30–50 MB | instalação via APT |
| samtools | 45–60 MB | instalação via APT |
| bcftools | 40–60 MB | instalação via APT |
| vcftools | 30–50 MB | instalação via APT |
| fastqc (CLI) | 300–350 MB | requer perl; GUI removida |

---

# Arquitetura Recomendada

### Por que separar containers?

Embora um container completo facilite o uso interativo, **pipelines modernos em bioinformática preferem containers especializados**, seguindo diretrizes de plataformas como:

- Broad Institute (GATK)
- Terra.bio
- DNAnexus
- SevenBridges
- Nextflow Tower
- Dockstore / BioContainers

A separação melhora:

### Segurança  
Menor superfície de ataque.

### Reprodutibilidade  
Cada etapa define explicitamente a versão da ferramenta.

### Escalabilidade  
Plataformas cloud fazem cache de cada container isoladamente.

### Deploy rápido  
Containers pequenos baixam rapidamente, tão importante em cluster como em CI/CD.

### Modularidade  
Atualizar `minimap2` não exige rebuild de FastQC, por exemplo.

---

# Exemplos de uso em workflows

### Nextflow

```nextflow
process FASTQC {
    container 'myrepo/fastqc:latest'
    input: file(reads)
    output: file("*.html")

    script:
    """
    fastqc $reads -o .
    """
}

process ALIGN {
    container 'myrepo/minimap2:latest'
    input: file(reads)
    output: file("aln.sam")

    script:
    """
    minimap2 -ax sr ref.mmi $reads > aln.sam
    """
}
```

---

# Sobre este repositório

Este conjunto de ambientes foi desenvolvido como parte do meu trabalho como bioinformata, como foco em:
- arquitetura de containers para pipelines genômicos/transcriptômicos
- seguraça e reprodutibilidade computacional
- otimização de imagens para plataformas de análise de alto desempenho
- boas práticas de engenharia de software aplicadas à bioinformática

O objetivo é fornecer ambientes claros, organizados e adequados tanto para pesquisa acadêmica quanto para produação em NGS.

## Estrutura do repositório

```markdown
.
├── README.md
└── containers/
    ├── monolithic/
    │   ├── Dockerfile
    │   └── README.md
    └── minimal-tools/
        ├── minimap2/
        │   ├── Dockerfile
        │   └── README.md
        ├── fastqc/
        ├── fastp/
        ├── samtools/
        ├── bcftools/
        ├── vcftools/
        └── bwa/
```