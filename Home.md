Bem vindo ao meu dotfiles-conf wiki!
***


## Atalhos do meu vim

|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|**_NerdTree_**||`F3` |F3 abre o NerdTree|
|**_NerdTree_**||`i` ou `s`|Abre arquivo na horizontal ou vertical|
|**_Splint_**|`Ctrl` | `w`  `n`|Divide janela atual na horizontal|
|**_Splint_**|`Ctrl` | `w`  `v`|Divide janela atual na vertical|
|**_Splint_**|`Ctrl` | `w`  `c`|Fecha splint focado|
|**_Splint_**|`Ctrl`|`j` ou `k` ou `h` ou `l`|para navegar entre os splinters|
|**_Splint_**|`,`|`F11` ou `F12`|Para travar/destravar as divisões e poder/desfazer mover ao mesmo tempo|
|**_Splint_**|`Ctrl` | `w`  `\|`|Aumenta split atual na vertical||
|**_Splint_**|`Ctrl` | `w`  `_`|Aumenta split atual na horizontal|
|**_Splint_**|`Ctrl` | `w`  `=`|Volta ao tamanho padrão|
|**_Easymotion_**|`,`|`s`|Digite a letra que esta na palavra mostrada na tela e aperte enter|
|**_fzf_**|`,`|`e`|Abre um arquivo que esta dentro de uma pasta com fuzzy|
||`,`|`t` `e`|Abre um arquivo como se estiverse em um terminal|
||`Ctrl`|`p`|Auto completar|
||`,`|`b`|Jeito antigo de navegar entre buffers|
||`,`|`s` `h`|Execulta shell em um buffer no vim|
|||`z` `z`|Centraliza tela|
|||`z` `t`|Ir para o topo da tela|
|||`z` `b`|Mosta a parte inferior da tela|

# git
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|| `,` | `g` + `a` | Git write|
|| `,` | `g` + `c` | Git commit|
|| `,` | `g` + `s` | Git status|
|| `,` | `g` + `b` | Git blame|
|| `,` | `g` + `d` | Git vdiff|
|| `,` | `g` + `r` | Git remove|
|| `,` | `g` + `s` + `h` | Git push|
|| `,` | `g` + `l` + `l` | Git pull|

# scrollbind
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
||`,`|F11|Liga o scroll sincronizado na divisão de tela|
||`,`|F12|Desliga o scroll sincronizado na divisão de tela|

# buffer
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|| `,` |x| Vai para o Buffer da direita|
|| `,` |z| Vai para Buffer da esquerda|
|| `,` |c| Fecha Buffer atual|
|| `\` |o| Abrir arquivos recentes|


# tab modo visual
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|||`>` + `>`|tab para a direira|
|||`<` + `<`|tab para a esquerda|

# tab modo inserção
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|||`ctrl` + `t`|tab para a direira|
|||`ctrl` + `d`|tab para a esquerda|

# atalhos para modificar palavras enquanto modo visual...
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|||`c` + `i` + `w` | modifica uma palavra|
|||`c` + `i` + `p` | modifica um parágrafo|
|||`c` + `i` + `s` | modifica uma sentença|
||| `shift` + `C` | modifica até o final da linha|

# selecionando com modo visual
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
||| `v` + `i` + `w` | seleciona uma palavra modo visual|
||| `v` + `i` + `p` | seleciona um paragrafo|

# ver mudanças com o git no neovim
|Plug/Recurso|Tecla|Combinação|Descrição|
|:---|:---|:---|:---|
|**_GV_**| `,` | `g` | mostra um histórico  de modificações gerais|
|**_GV_**| `,` | `G` | mostra um histórico  de modificações no arquivo local|