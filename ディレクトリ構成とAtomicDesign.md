# Atomic Design + ducks

[link](https://demo.patternlab.io/?p=viewall-organisms-all)

### [大前提]正解なし, プロジェクトによって合わせる

## atoms

- **Atomic**: button, label...
- **Atomic**: 再利用

## molecules

- **Atomic**: button+label+input, listitem?...
- **Atomic**: 再利用

## organisms

- **Atomic**: forms, modal, List, Header, Footer
- **Atomic**: 他 organisms を利用しても可
- **Atomic**: section で区切る単位かどうか
- **Atomic**: 他 template で再利用考えない
- ~~redux と connect する~~ => 他 component の共通ロジック渡せないなど不都合あり

## templates

- **Atomic**: Header, Contents, Footer など organisms を配置
- **redux**: container component はここにデータを挿入 => 共通ロジック等はここで記述し、各 component に props で渡す
- **redux**: 他 container データも利用する

## pages

- **Atomic**: 基本使わない => react では、App.js を pages として扱うことにする
- **redux**: react-router-dom で各 template を切り替える

# ディレクトリ構成
## Link
- [template](https://github.com/reduxjs/cra-template-redux)  
- [official](https://codesandbox.io/s/rtk-github-issues-example-03-final-ihttc?from-embed)

## Example
- api/
- app/
  - app
  - store
- components/
  - molecules/
  - atoms/
- features/  
  **page単位で切る, それ以下は切っても切らなくても ↓ex**
  - issue/  
    - details/ **<= page**
      - slice  
      または、modulesディレクトリにして配下にaction, reducer, tests...などreducksパターン
      - template
      - organisms
      - tests
    - list/ **<= page**
  - user/
    - insight **<= page**
    - settings **<= page**
- utils/
- index