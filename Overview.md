# Overview

C/C++用の neosnippet 向けスニペットです。

## 最小限の規則

### ブラケット、リテラルの展開

以下の様に展開されます。

* `()`
    * `( ${1:#:contents} )${0}`


* `[]`
    * `[ ${1:#:number or contents} ]${0}`



* `{}`
    * `{ ${1:#:contents} }${0}`



* `<>`
    * `< ${1:#:contents} >${0}`



* `''`
    * `'${1:#:charactor}'${0}`



* `""`
    * `"${1:#:string}"${0}`



### キーワードの展開

各種キーワードは以下の様に展開されます。

* [keyword]
    * [keywoard] ${1:#:process}${0}


これら2つのスニペットを組み合わせて利用していきます。

1.  ```c
    typedef
    ```
2.  ```c
    typedef ${1:#:typename} ${2:#:new typename};${0}
    ```
3.  ```c
    typedef struct ${2:#:new typename};${0}
    ```
4.  ```c
    typedef struct ${1:#:typename} ${2:#:variable_or_process}${0} ${2:#:new typename};${0}
    ```
5.  ```c
    typedef struct Container ${2:#:variable_or_process}${0} ${2:#:new typename};${0}
    ```
6.  ```c
    typedef struct Container {} ${0} ${2:#:new typename};${0}
    ```
7.  ```c
    typedef struct _Container { ${1:#:contents} }${0} ${0} ${2:#:new typename};${0}
    ```
8.  ```c
    typedef struct _Container { 
      int x;
      int y;
    }${0} ${0} ${2:#:new typename};${0}
    ```
9.  ```c
    typedef struct _Container { 
      int x;
      int y;
    } ${0} ${2:#:new typename};${0}
    ```
10. ```c
    typedef struct _Container { 
      int x;
      int y;
    } ${2:#:new typename};${0}
    ```
11. ```c
    typedef struct _Container { 
      int x;
      int y;
    } Container;${0}
    ```
12. ```c
    typedef struct _Container { 
      int x;
      int y;
    } Container;
    ```
