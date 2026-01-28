```sh
APPNAME="myapp"
VERSION="0.1.0"

foo() {
  TARGET_OS="$1"
  TARGET_ARCH="$2"

  DIST_DIR="$APPNAME-$VERSION.$TARGET_OS-$TARGET_ARCH"
  mkdir $DIST_DIR
  CGO_ENABLED=0 GOOS="$TARGET_OS" GOARCH="$TARGET_ARCH" go build -o $DIST_DIR/$APPNAME

  cp ./config_sample.yaml $DIST_DIR/config.yaml

  tar -zcf $DIST_DIR.tar.gz $DIST_DIR
}

foo linux amd64
foo linux arm64
foo darwin arm64
foo darwin amd64
```