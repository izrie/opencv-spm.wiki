# opencv-ios-sdk
opencv 에서 xcframework 를 제공해주지 않아서, 별도 빌드로 생성하는 ios sdk

## 주의
- 현재 binary url 접근시에 auth 가 필요한 경우에 대한, 지원이 SPM 에서 불가능하여 사용할 수 없다.

# opencv ios 관리하기

## 사전 준비
----
1. cmake 를 설치한다.

```sh
% # brew install cmake 현재 기준에서 최신 버전인 3.25.3 에서는 소스 생성에 문제가 있어서, 빌드시 컴파일이 안된다.
% # 3.24.4 를 소스로 받아서 빌드해야 한다.
% ./configure && sudo make install
```

2. `python` 실행이 가능한지 확인한다.
```sh
% whereis python

# 해당 파일이 없는 경우
% cd /usr/local/bin
% ln -s /Applications/Xcode.app/Contents/Developer/usr/bin/python3 python
```

## 빌드하기
----
1. opencv 소스를 clone 한다.<br/>참고 URL : [OpenCV - Installation in iOS](https://docs.opencv.org/4.6.0/d5/da3/tutorial_ios_install.html)
2. 기기용인 `iphoneos` sdk 와 시뮬레이터용인 `iphonesimulator` sdk 를 이용한 빌드를 각각 따로 만들어야 한다. <br/>주의할 점은 기본 설정으로 framework 이름이 `opencv2` 인데, 변경해선 안된다는 점이다.
```sh
# for iphoneos
python opencv/platforms/ios/build_framework.py ios \
  --opencv opencv --contrib opencv_contrib \
  --iphoneos_archs arm64 \
  --disable-bitcode --disable-swift --build_only_specified_archs \
  --iphoneos_deployment_target 14.0

# 이름 변경
mkdir ios/device && mv ios/opencv2.framework ios/device/opencv2.framework

# for iphonesimulator
python opencv/platforms/ios/build_framework.py ios \
  --opencv opencv --contrib opencv_contrib \
  --iphonesimulator_archs x86_64,arm64 \
  --disable-bitcode --disable-swift --build_only_specified_archs \
  --iphoneos_deployment_target 14.0

# 이름 변경
mkdir ios/simulator && mv ios/opencv2.framework ios/simulator/opencv2.framework

# 디렉토리 변경
cd ios

# xcframework 생성
xcodebuild -create-xcframework -framework device/opencv2.framework -framework simulator/opencv2.framework -output opencv2.xcframework
```

## 배포준비
----
`xcodebuild -create-xcframework` 명령어를 통해 생성된 폴더를 zip 으로 압축한다.

## 참고
----
1. checksum 을 얻는 방법
----
```
shasum -a 256 /path/to/file.zip
```
