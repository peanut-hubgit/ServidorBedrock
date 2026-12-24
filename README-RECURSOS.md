# Recursos do ServidorBedrock

O arquivo `src/resources.zip` original ultrapassa o limite de 100 MB
por arquivo do GitHub e, por isso, foi mantido dividido em partes.

Para reconstruí-lo na pasta `src`, execute:

```bash
cd src
cat $(printf '%s\\n' resources.zip.part* | sort -V) > resources.zip
unzip -t resources.zip
```

Não envie o arquivo combinado para o GitHub. As partes são os arquivos
versionados e permitem reconstruir o ZIP original.
