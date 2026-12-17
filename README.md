# Fênix OS — kit de construção da ISO (protótipo)

Este repositório é uma configuração inicial de Debian Live 12 (Bookworm) amd64 com XFCE, utilitários, Java e Wine, além do papel de parede Fênix.

**Não é a ISO pronta.** A ISO precisa ser compilada por `live-build` em um ambiente Debian/Ubuntu com internet. O ambiente de execução usado para preparar este pacote não conseguiu acessar os repositórios Debian, então não foi possível compilar nem testar uma ISO aqui.

## Compilação em Debian/Ubuntu
Abra um terminal na pasta deste projeto e execute:

```bash
sudo apt update
sudo apt install -y live-build debootstrap xorriso squashfs-tools
sudo lb config
sudo lb build
```

A ISO resultante deverá aparecer na pasta do projeto. O primeiro build pode demorar e baixar vários GB.

## Compilação em nuvem
O workflow `.github/workflows/build-iso.yml` permite compilar com GitHub Actions. Crie um repositório GitHub, envie o conteúdo deste kit e execute Actions > Build Fenix OS ISO > Run workflow. O resultado ficará em Artifacts.

## Avisos
- Este é um protótipo inicial; não foi compilado nem testado.
- A configuração é somente amd64. A edição 32-bit será um projeto separado, pois não compartilha o mesmo conjunto de pacotes e suporte moderno.
- `wine` e `default-jre` podem exigir ajustes conforme a disponibilidade dos pacotes e a arquitetura.
- Steam/Proton não foi incluído: suporte depende de GPU, arquitetura, drivers e requisitos atuais do Steam.
- Não instalar em disco físico durante testes. Use somente uma VM com disco virtual vazio.
