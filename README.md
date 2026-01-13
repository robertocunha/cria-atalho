# criaAtalho

`criaAtalho` é um pequeno script em Bash para Linux que cria atalhos (`.desktop`) na área de trabalho a partir de uma URL, tentando automaticamente baixar e associar o favicon do site como ícone.

Este projeto foi criado **com fins didáticos**, como exercício prático envolvendo:
- shell script
- manipulação de strings
- criação de arquivos `.desktop`
- permissões de execução
- uso de ferramentas comuns do sistema Linux

---

## Motivação

No Ubuntu (e em outros desktops Linux), é possível criar atalhos arrastando a barra de endereços do navegador para o desktop, mas o ícone resultante costuma ser genérico.

Este script automatiza o processo, gerando:
- um arquivo `.desktop` funcional
- um nome baseado no domínio do site
- um ícone personalizado a partir do favicon, quando disponível

---

## Uso

```bash
criaAtalho https://exemplo.com
```

O comando cria um arquivo:

```
~/Desktop/exemplo.com.desktop
```

e tenta salvar o ícone em:

```
~/.local/share/icons/custom/exemplo.com.png
```

---

## Como o script funciona (visão técnica)

### 1. Validação de entrada

O script espera uma URL como primeiro argumento:

```bash
URL="$1"
```

Se nenhum argumento for passado, ele exibe uma mensagem de uso e encerra.

---

### 2. Extração do domínio

O domínio da URL é extraído usando `sed`, removendo o protocolo (`http://` ou `https://`) e qualquer caminho adicional:

```bash
BASE=$(echo "$URL" | sed -E 's#https?://##' | sed 's#/.*##')
```

Esse valor é usado como:
- nome do aplicativo
- nome do arquivo `.desktop`
- nome do arquivo de ícone

---

### 3. Download do favicon

O script tenta baixar o favicon padrão do site:

```bash
curl -fs "$URL/favicon.ico"
```

Se o download for bem-sucedido:
- tenta converter o `.ico` para `.png` usando `convert` (ImageMagick)
- se a conversão falhar, copia o `.ico` diretamente

Se não for possível obter o favicon, o script usa um ícone genérico (`applications-internet`).

---

### 4. Criação do arquivo `.desktop`

O atalho é criado diretamente via shell usando um *here-document*:

```bash
cat > "$DESKTOP_FILE" <<EOF
[Desktop Entry]
...
EOF
```

O campo `Exec` usa `xdg-open`, garantindo que a URL seja aberta no navegador padrão do sistema.

---

### 5. Permissão de execução

O arquivo `.desktop` é marcado como executável:

```bash
chmod +x "$DESKTOP_FILE"
```

Isso é necessário para que o ambiente gráfico reconheça o atalho como um aplicativo válido.

---

## Dependências

- `bash`
- `curl`
- `xdg-open`
- `sed`
- opcional: `ImageMagick` (para converter `.ico` em `.png`)

Sem o ImageMagick, o script continua funcionando, apenas usando o favicon original.

---

## Observações

- O script **não trata casos mais complexos**, como sites que definem favicon apenas via HTML.
- O foco é clareza e aprendizado, não cobertura total de edge cases.
- O código foi mantido propositalmente simples para facilitar leitura e experimentação.

---

## Licença

Uso livre para estudo, modificação e adaptação.
