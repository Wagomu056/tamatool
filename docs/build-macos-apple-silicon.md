# macOS (Apple Silicon) でのビルド手順

## 前提条件

- macOS on Apple Silicon (M1/M2/M3/M4)
- Xcode Command Line Tools
  ```bash
  xcode-select --install
  ```

## 依存ライブラリのインストール

同梱の `mac/libs/` は x86_64 向けにビルドされているため、Apple Silicon では使用できない。
Homebrew で ARM ネイティブのライブラリをインストールする。

```bash
brew install sdl2 sdl2_image libpng
```

## Makefile の修正

`tamatool/mac/Makefile` に対して以下の2点を変更する。

### 1. ライブラリパスの変更

同梱の `libs` ではなく Homebrew のパスを参照するように変更。

```diff
-SDL_ROOT = libs
-SDL_IMAGE_ROOT = libs
-LIBPNG_ROOT = libs
+SDL_ROOT = /opt/homebrew
+SDL_IMAGE_ROOT = /opt/homebrew
+LIBPNG_ROOT = /opt/homebrew
```

### 2. install_name_tool の処理を変更

元の Makefile はリンク後にライブラリパスを `@executable_path/` に書き換えている。
これは同梱 dylib を実行ファイルと同じディレクトリに配置する前提の処理であり、Homebrew のライブラリを使う場合は不要。

```diff
-	@install_name_tool -change $$(otool -L $(TARGET) | grep libSDL2-2.0.0.dylib | cut -d ' ' -f 1 | sed -e 's/	//g') @executable_path/libSDL2-2.0.0.dylib $(TARGET)
-	@install_name_tool -change $$(otool -L $(TARGET) | grep libSDL2_image-2.0.0.dylib | cut -d ' ' -f 1 | sed -e 's/	//g') @executable_path/libSDL2_image-2.0.0.dylib $(TARGET)
-	@install_name_tool -change $$(otool -L $(TARGET) | grep libpng16.16.dylib | cut -d ' ' -f 1 | sed -e 's/	//g') @executable_path/libpng16.16.dylib $(TARGET)
+	@install_name_tool -add_rpath $(SDL_ROOT)/lib $(TARGET) 2>/dev/null || true
```

## ビルド

```bash
cd tamatool/mac
make clean
make
```

## 実行

`res/` ディレクトリが相対パスで参照されるため、`tamatool/` ディレクトリから実行する。

```bash
cd tamatool
./mac/tamatool ../rom/rom.bin
```
