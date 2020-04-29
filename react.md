# パッケージ管理

- npm
- npx

# コマンド

## プロジェクト作成

- npx create-react-app react-primer
  - create-react-app を一時的にインストール
  - react-primer というプロジェクト名でプロジェクト作成

## run

- yarn start => react-scripts コマンドで ReactApp を起動

# lib
- redux
- react-redux
- redux-thunk

- jest
- babel
- redux-mock-store => 非同期ActionCreatorやMiddleWareの動作確認に使用
```js
import configureMockStore from 'redux-mock-store'
import thunk from 'redux-thunk'
import axios from 'axios'
import { fetchQuizes, FETCH_QUIZZES_REQUEST, FETCH_QUIZZES_SUCCESS, FETCH_QUIZZES_FAILUER } from '../../actions/QuizActionCreator'

// jestの機能でaxiosをMock化
jest.mock('axios')

// テストで使用するmiddlewareをセット
const middleWare = [thunk]
// storeのMock化
const mockStore = configureMockStore(middleWare)

describe('', () => {
  it('', async () => {
    const expectResults = [
      'sample1',
      'sample2'
    ]

    // mockした値の戻り値をmockResolvedValueの引数に指定
    axios.get.mockResolvedValue({
      data: {
        results: expectResults
      }
    })

    const store = mockStore()
    await store.dispatch(fetchQuizes())

    expect(store.getActions()).toStrictEqual([
      {
        type: FETCH_QUIZZES_REQUEST
      },
      {
        type: FETCH_QUIZZES_SUCCESS,
        data: {
          results: expectResults
        }
      }
    ])
  })
})
```

# クラスコンポーネント
- state の初期値は constructor でセット
- state の更新は setState を使う(使わないと再描写されない)
- props の値を更新する場合は props の値を state にセット => state の値を更新する

## コンポーネントライフサイクル
- マウント時
  - componentDidMount
- 更新時
  - componentDidUpdate
- マウント解除時
  - componentWillUnmounts

# react-redux
## 責任
- react => 表示の責任
  - redux を把握しない
  - props のコールバック関数を実行
- redux => state 管理の責任
- react-redux => 橋渡し(Container)
  - Store から state を取得し、(加工し)react に props で渡す
  - dispatch を使って Store の state を更新する

## 生成
- Container は connect メソッドを使用して作成
- connect(mapStateToProps, mapDispatchToProps)(作成する ContainerComponent)
- 作成した Container は JSX に挿入可能
- Provider をルートコンポーネントにセットすることで配下全ての ContainerComponent で store が扱える

```jsx
import { Provider } from "react-redux";
import store from "./store";

ReactDom.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById("root")
);
```

1. Provider で redux の store を参照
1. ルートにセットした Provider の store を ContainerComponent が参照
1. ContainerComponent の connect メソッドで ContainerComponent 生成
1. ContainerComponent から PresentationComponent に props で、state と dispatch のコールバック関数を渡す

# Test
## models
- インスタンスメソッドが正しく実行されるか

## actions
- actionCreatorのメソッドを実行し、正しいtypeや値が返ってくるか

## reducers
- アクション, initialStateを作成し、reducerのメソッドを実行  
  正しい値(newState)が返ってくるか

## store
- storeのgetStateメソッドを実行し、返ってくるstoreのstateが正しいか  
  ※getStateで返ってくるプロパティ名はcombineReducerで指定したプロパティ名