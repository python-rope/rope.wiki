There are a number of Vim integrations for using Rope:

Feature matrix (note: currently incomplete!):

| Features                     | ropevim     | python-mode | python-lsp-server |
|                              |             |             | pylsp-rope        |
| ---------------------------- | ----------- | ----------- | ----------------- |
| Renaming                     | ✔️          | ✔️          | ❌        |
| Extract method               | ✔️          | ✔️          | ✔️        |
| Extract variable             | ✔️          | ✔️          | ✔️        |
| Move module/global/method    | ✔️          | buggy       | ❌        |
| Inlining                     | ✔️          | ✔️          | ✔️        |
| Use function                 | ✔️          | ✔️          | ❌        |
| Restructure                  | ✔️          | ❌          | ❌        |
| Introduce Factory            | ✔️          | ❌          | ❌        |
| Change method signature      | ✔️          | ✔️          | ❌        |
| Transform module to package  | ...         | ...         | ❌         |
| Encapsulate Field            | ...         | ...         | ❌         |
| Method to method object      | ...         | ...         | ❌         |



vim-lsp:

``` vim
autocmd User lsp_setup call lsp#register_server({
    \ 'name': 'pylsp',
    \ 'cmd': {server_info->['pylsp']},
    \ 'whitelist': ['python'],
    \ })
```