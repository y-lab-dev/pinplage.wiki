## npm ci

- git clone した後にnode_moduleをインストールする。package-lock.json参照
- 環境を再現して欲しい場合には更新したpackage-lock.jsonをpush

## npm install

- package.json を参照。バージョンが変わって動かなくなる可能性あり
- 実際に入れたパッケージのバージョンはpackage-lock.jsonを参照

## npm audit fix

パッケージの脆弱性は一部解消されるが動かなくなる可能性あり。

