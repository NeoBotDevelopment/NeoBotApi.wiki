NeoBotに制作したモジュールを読み込ませるには`module.yaml`ファイルをリソースフォルダに配置する必要があります。

```yaml
name: "SampleModule"
version: 1.0.0
authors: [NAFU_at]
website: "https://toybox.nafuchoco.page/"
main: "page.nafuchoco.samplemodule.Main"
additionalIntents:
  - GUILD_VOICE_STATES
  - GUILD_MEMBERS
```

対応している項目と内容は以下の通りです。
<table>
  <tbody>
    <tr>
      <td style="text-align:center">項目名</td>
      <td style="text-align:center">必須</td>
      <td style="text-align:center">説明</td>
      <td style="text-align:center">設定例</td>
      <td style="text-align:center">備考</td>
    </tr>
    <tr>
      <td>name</td>
      <td><strong>必須</strong></td>
      <td>モジュール名</td>
      <td>name:SampleModule</td>
      <td>
        <ul>
          <li>モジュールのデータフォルダは、このname設定により決定されます。例 : ./modules/(name)</li>
          <li>モジュールのjarファイルのファイル名は、name設定と同一にすることが 推奨されます。例 : 'SampleModule.jar" </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>version</td>
      <td><strong>必須</strong></td>
      <td>バーション</td>
      <td>version: 1.0.0</td>
      <td>
        <ul>
          <li>バージョン情報を記載してください。</li>
          <li>Semantic Versioning 2.0.0の形式に準拠している必要があります。</li>
          <li>モジュール情報として返されます。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>説明</td>
      <td>description: サンプル</td>
      <td>
        <ul>
          <li>モジュールが提供している機能の概要を記載してください。</li>
          <li>モジュール情報として返されます。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>authors</td>
      <td></td>
      <td>開発者名 </td>
      <td>authors: [NAFU_at, hoge]</td>
      <td>
        <ul>
          <li>開発者名を記載してください。</li>
          <li>モジュール情報として返されます。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>website</td>
      <td></td>
      <td>ウェブサイト</td>
      <td>website: https://example.com</td>
      <td>
        <ul>
          <li>モジュール情報として返されます。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>main</td>
      <td><strong>必須</strong></td>
      <td>メインクラス</td>
      <td>main: com.example.sample.Main</td>
      <td>
        <ul>
          <li>NeoModuleクラスを拡張(extends)したモジュールのメインクラスを記載してください。</li>
          <li>パッケージ名を含めた、メインクラスのフルネームで記載してください。</li>
          <li>例えば、パッケージ名がcom.example.sample で、クラス名がMainなら、com.example.sample.Mainと記載してください。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>dependency</td>
      <td></td>
      <td>依存モジュール</td>
      <td>dependency: [HogeHoge, fugafuga]</td>
      <td>
        <ul>
          <li>自分のモジュールを起動するために必要となる、他のモジュールの一覧を記載します。</li>
          <li>他モジュールの“name"設定名で、記載してください。</li>
          <li>ここに設定されたモジュールが見つからない場合は、モジュールの起動でエラーになります。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>loadBefore</td>
      <td></td>
      <td>先に起動すべきモジュール</td>
      <td>loadBefore: [HogeHoge, fugafuga]</td>
      <td>
        <ul>
          <li>他モジュールの“name"設定名で、記載してください。</li>
          <li>ここに記載されているモジュールが、自分のモジュールよりも後にロードされるようになります。</li>
          <li>複数のモジュールがloadBefore設定で互いに依存していたとしても、モジュールを起動することができます。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>requiredVersion </td>
      <td></td>
      <td>必須バージョン</td>
      <td>required Version: 2.0.0</td>
      <td>
        <ul>
          <li>モジュールを起動するために必要となる、NeoBotCoreのバージョンを指定します。</li>
          <li>Semantic Versioning 2.0.0の形式に準拠している必要があります。</li>
          <li>プレリリースバージョンは判定しません。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>additionalIntents </td>
      <td></td>
      <td>追加インテント</td>
      <td>additionalIntents: [ GUILD_VOICE_STATES ]</td>
      <td>
        <ul>
          <li>モジュールが必要となる追加インテントを指定します。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>