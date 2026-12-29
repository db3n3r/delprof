# delprof

Script para Windows que apaga perfis de usuário: a chave no registro e a pasta em `C:\Users`.

> **Atenção:** os perfis são apagados de vez, com documentos, área de trabalho e configurações. O script não pede confirmação. Faça backup e confira as regras abaixo antes de rodar.

## O que é apagado

- **Pastas:** tudo em `C:\Users` que tenha o número `8` em qualquer parte do nome, como `81234` ou `joao8`.
- **Registro:** as chaves de `ProfileList` dos perfis cuja pasta começa com `8`, como `C:\Users\81234`.
- **Usuário `aa`:** só a chave no registro, e só na máquina em que o SID é o que está escrito no script. A pasta não é apagada.

## O que é preservado

- Pastas sem o número `8` no nome.
- Perfis com `Public`, `Defaultuser0` ou `sdrds` no nome, mesmo que tenham o número `8`.

## Como ajustar as exceções

A lista fica no início de `delprof.bat`, com os nomes separados por espaço:

```bat
set "PRESERVAR=Public Defaultuser0 sdrds"
```

Para preservar também o perfil `81234`:

```bat
set "PRESERVAR=Public Defaultuser0 sdrds 81234"
```

Vale qualquer parte do nome, sem diferenciar maiúsculas de minúsculas. Não deixe a lista vazia.

A lista não vale para o usuário `aa`, que é tratado à parte.

## Como usar

1. Encerre a sessão dos usuários que serão apagados. Arquivos em uso impedem a remoção.
2. Abra o Prompt de Comando como administrador.
3. Rode o script com `cmd /c`, para que a janela continue aberta e mostre o resultado:

```bat
cmd /c "C:\caminho\do\delprof.bat"
```

Cada pasta aparece como `removido` ou `ERRO: nao foi possivel remover`. O script tenta duas vezes, então a mesma pasta pode aparecer com erro na primeira tentativa e como removida na segunda.
