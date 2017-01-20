Pessoal corrigi o código e o disponibilizei em: https://github.com/pedosb/linuxnredesintro/blob/master/image-downloader/client.c

O problema era realmente que assumimos que função `ssize_t read(int fd, void *buf, size_t count);` estava lendo exatamente `count` bytes, mas não era o caso e foi necessário checar o quantidade de bytes lidos.

Nesse sentido vejo as tarefas como follow up:

## Tarefas básicas

1. Rodar o código e ver se funciona no seu ambiente.
2. Documentar o código com comentário linha a linha, comentários devem dizer o porque e não o que se está fazendo.
3. Melhorar o código para verificar o retorno das funções e informar o usuário se algum erro impedir o programa de continuar (por exemplo não conseguir abrir o socket ou o arquivo).
4. Responder o porque da função `read` não ler exatamente a quantidade de bytes informada em `count`.

## Tarefas avançadas

5. Expandir o código para que possa ser feito download de uma imagem de tamanho arbitrário.
    Dica: você vai precisar ler o cabeçalho `Content-Length` da resposta do servidor https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.13
6. Expandir o código para baixar uma imagem em qualquer formato e não só PNG.
    Dica: você vai precisar ler o cabeçalho `Content-Type` da resposta do servidor https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.17
7. Melhorar o código para passar o nome do servidor e não o IP.
    Dica: você pode usar a função [`gethostbyname`](https://linux.die.net/man/3/gethostbyname)
8. Receber a URL HTTP da imagem como argumento para seu programa, no `argc` e `argv` da `main`.
    Dica: você vai precisar fazer um parse na string recebida e separar o `host` para pegar o IP e o `path` para a imagem https://en.wikipedia.org/wiki/Uniform_Resource_Locator

# Soluções

Tenho as soluções, quem quiser pode me escrever com sua proposta (ou fazer um pull request) que eu mostro a solução.