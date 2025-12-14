
# Monolithic Bioinformatics Environment

Este diretório contém o Dockerfile responsável pela construção de um **ambiente bioinformático completo**, contendo diversas ferramentas pré-instaladas no mesmo container.

Esta imagem é adequada para:

- experimentação local  
- aprendizado e demonstrações  
- ambientes interativos de análise  
- usuários que preferem uma experiência "tudo pronto"  

---

## Ferramentas incluídas

- samtools  
- bcftools  
- minimap2  
- bwa  
- fastqc (CLI)  
- fastp  
- vcftools  

Instaladas por meio do Homebrew, garantindo atualização e consistência entre versões.

---

## Vantagens deste modelo

- experiência unificada
- ideal para desenvolvimento e testes
- reduz o número de containers necessários para uso local

---

## Desvantagens em produção

- imagem maior (≈ 1.5–2.0 GB)  
- maior superfície de ataque  
- pipelines menos modulares  
- dependências acopladas em um único ambiente

Por esses motivos, recomenda-se utilizar **as imagens minimalistas individuais** em pipelines automatizados e ambientes de produção.

---

## Execução

Construção:

```bash
docker build -t bioinfo-all-in-one .
```