> main.xaml
```xaml
<!DOCTYPE xdml>
<x:Page
        xmlns:x="https://github.com/miao17game/xdml/wiki/xdml"
        xmlns:bind="https://github.com/miao17game/xdml/wiki/bind"
        xmlns:flutter="https://github.com/flutter/flutter/wiki"
        path="./demo.dart"
        class="MyApp">
    <x:Reference>
        <x:Import path="package:flutter/material.dart"></x:Import>
    </x:Reference>
    <x:Template x:ref="appBarTpl">
        <AppBar>
            <Text x:slot="title">{{ 'Welcome to Flutter' + ' ' + _platformVersion }}</Text>
        </AppBar>
    </x:Template>
    <x:Template x:ref="fuckYou">fuck you !</x:Template>
    <MaterialApp
            x:host="build"
            bind:title="titleText">
        <Scaffold
                x:slot="home"
                bind:appBar="appBarTpl">
            <Text
                    x:slot="body"
                    x:if="a == null">xxxxxx</Text>
            <Column
                    x:slot="body"
                    x:else=""
                    mainAxisAlignment="{{ MainAxisAlignment.center }}">
                <x:NodeList
                        x:slot="children"
                        type="Widget">
                    <Text x:if="a is Map<dynamic, dynamic> && a.containsKey('b')">{{ a['b'] + '2#232#' }}</Text>
                    <Text>{{ a['b'] + '2#242#' }}</Text>
                    <Text>{{ fuckYou }}</Text>
                </x:NodeList>
            </Column>
        </Scaffold>
    </MaterialApp>
</x:Page>
```

> main.dart
```dart
import 'dart:async';
import 'package:flutter/services.dart';
import 'package:xdml/metadata.dart';
import 'package:demo/demo.dart';
import 'package:flutter/material.dart';
import 'main.binding.dart';

void main() => runApp(MyApp());

class MyApp extends StatefulWidget {
  @override
  _MyAppState createState() => _MyAppState();
}

@Binding('main.xaml')
class _MyAppState extends State<MyApp> {
  String _platformVersion = 'Unknown';
  final String titleText = 'Hello World';
  int _inner(int v) {
    return 555555 + v;
  }

  @override
  void initState() {
    super.initState();
    initPlatformState();
  }

  Future<void> initPlatformState() async {
    String platformVersion;
    try {
      platformVersion = await Demo.platformVersion;
    } on PlatformException {
      platformVersion = 'Failed to get platform version.';
    }
    if (!mounted) return;
    setState(() {
      _platformVersion = platformVersion;
    });
  }

  @override
  Widget build(BuildContext context) {
    var a = {"a": 23, "b": "2342"};
    print(_inner(a['a']));
    var titleText = this.titleText;
    var _platformVersion = this._platformVersion;
    // generated automatically
    return bindXDML(context, a, titleText, _platformVersion);
  }
}

```

generated automatically:
> main.binding.dart
```dart
import 'package:flutter/material.dart';

Widget bindXDML(BuildContext context, dynamic a, dynamic titleText,
    dynamic _platformVersion) {
  var appBarTpl =
      AppBar(title: Text('Welcome to Flutter' + ' ' + _platformVersion));
  var fuckYou = 'fuck you !';
  return MaterialApp(
      title: titleText,
      home: Scaffold(
          appBar: appBarTpl,
          body: a == null
              ? Text('xxxxxx')
              : Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: <Widget>[
                      if (a is Map<dynamic, dynamic> && a.containsKey('b'))
                        Text(a['b'] + '2#232#'),
                      Text(a['b'] + '2#242#'),
                      Text(fuckYou)
                    ])));
}

```