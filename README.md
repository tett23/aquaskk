aquaskk
=======

An input method without morphological analysis.

## How to build

### Build package/dmg
```
$ cd aquaskk/platform/mac
$ make pkg
$ make dmg
```

### Install debug build
After install AquaSKK package, you could replace `AquaSKK.app` with debug build.

```
$ cd aquaskk/platform/mac
$ make install
```

You might need logout/login to start new AquaSKK process.

### Install release build
After install AquaSKK package, you could replace `AquaSKK.app` with release build.

```
$ cd aquaskk/platform/mac
$ make install-rc
```

You might need logout/login to start new AquaSKK process.

# Troubleshoot
## Use with iTerm2/Apple Terminal.app
see http://mzp.hatenablog.com/entry/2015/03/15/213219

## Use with JetBrains products
see http://mzp.hatenablog.com/entry/2016/10/29/095435

## 文書変更時の CI

ビルドやテストの入力に当たらない文書だけを変更したときは、CI でビルドとテストを省略する。文書、ADR、記録に必要な検査は実行する。コード、設定、ビルド・テストの入力を含む変更では、既存の検査を実行する。 [workflow](.github/workflows/main.yml)
