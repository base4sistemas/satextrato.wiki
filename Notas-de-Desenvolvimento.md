## Dependência não Publicada

Às vezes, o desenvolvimento ocorre nesta biblioteca e, paralelamente, na 
biblioteca [PyESCPOS](https://github.com/base4sistemas/pyescpos), de modo
que esta última ainda não está publicada no PyPI. Quando essa situação
ocorrer, uma alternativa é incluir, temporariamente, a opção `--editable`
em `deps` nas seções de ambientes de testes, diretamente no arquivo `tox.ini`.

Por exemplo, se a biblioteca PyESCPOS estiver em uma pasta de mesmo nível
hierárquico da biblioteca SATExtrato, inclua `--editable` assim:

```ini
[testenv]
changedir = tests
deps =
    --editable=file:///{toxinidir}/../pyescpos
    pytest
commands = py.test --basetemp"{envtmpdir}" {posargs}
```

Isso funcionou usando **tox** versão 3.16.0 e **pytest* versão 5.4.3.

Se você conhece uma maneira mais fácil de resolver essa situação específica,
por favor, ensine editando esta página.