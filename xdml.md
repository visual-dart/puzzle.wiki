> main.xaml
```xaml
<!DOCTYPE xdml>
<!-- Page -->
<x:Page
        xmlns:x="https://github.com/miao17game/xdml/wiki/xdml"
        xmlns:bind="https://github.com/miao17game/xdml/wiki/bind"
        xmlns:flutter="https://github.com/flutter/flutter/wiki"
        path="./demo.dart"
        class="MyApp">

    <!-- ReferenceGroup -->
    <x:Reference>
        <x:Import path="package:flutter/material.dart"></x:Import>
    </x:Reference>

    <!-- PartialVuiew -->
    <x:ViewUnit ref="appBarTpl">
        <AppBar>
            <Text x:slot="title">{{ 'Welcome to Flutter' + ' ' + _platformVersion }}</Text>
        </AppBar>
    </x:ViewUnit>

    <x:ViewUnit ref="fuckYou">fuck you !</x:ViewUnit>

    <!-- PartialVuiewFn -->
    <x:ViewGenerator
            ref="itemFn"
            pass-context="BuildContext"
            pass-index="int"
            namedPass-source-xxx="String"
            var-ctx="context">
        <x:Execution>print("woshinidie")</x:Execution>
        <x:Execution>print(ctx)</x:Execution>
        <Text x:if="index % 2 == 0">123456</Text>
        <Text x:else="">654321</Text>
    </x:ViewGenerator>

    <!-- Host -->
    <MaterialApp
            x:host="build"
            bind:title="titleText">
        <Scaffold
                x:slot="home"
                bind:appBar="appBarTpl">
            <ListView.builder
                    x:slot="body"
                    x:if="a == null"
                    itemCount="{{ list.length }}"
                    itemBuilder="{{ itemFn }}" />
            <Column
                    x:slot="body"
                    x:else-if="a == 2222"
                    mainAxisAlignment="{{ MainAxisAlignment.center }}">
                <x:NodeList
                        x:slot="children"
                        type="Widget">
                    <Text x:if="a is Map<dynamic, dynamic> && a.containsKey('b')">{{ a['b'] + '2#232#' }}</Text>
                    <Text x:else-if="a == 55">666</Text>
                    <Text x:else-if="a == 556">6667</Text>
                    <Text x:else-if="a == 999">6467</Text>
                    <Text x:else="">999</Text>
                    <Text>{{ fuckYou }}</Text>
                </x:NodeList>
            </Column>
            <Text
                    x:slot="body"
                    x:else="">sbdx</Text>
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
    var list = [1, 2, 3, 4, 5, 6, 7, 8];
    var titleText = this.titleText;
    var _platformVersion = this._platformVersion;
    return bindXDML(context, a, list, titleText, _platformVersion);
  }
}

```

generated automatically:
> main.binding.dart
```dart
import 'package:flutter/material.dart';

Widget bindXDML(BuildContext context, dynamic a, dynamic list,
    dynamic titleText, dynamic _platformVersion) {
  var appBarTpl =
      AppBar(title: Text('Welcome to Flutter' + ' ' + _platformVersion));
  var fuckYou = 'fuck you !';
  var itemFn = (BuildContext context, int index) {
    var ctx = context;
    print("woshinidie");
    print(ctx);
    return;
  };
  return MaterialApp(
      title: titleText,
      home: Scaffold(
          appBar: appBarTpl,
          body: a == null
              ? ListView.builder(itemCount: list.length, itemBuilder: itemFn)
              : a == 2222
                  ? Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: <Widget>[
                          if (a is Map<dynamic, dynamic> && a.containsKey('b'))
                            Text(a['b'] + '2#232#')
                          else if (a == 55)
                            Text('666')
                          else if (a == 556)
                            Text('6667')
                          else if (a == 999)
                            Text('6467')
                          else
                            Text('999'),
                          Text(fuckYou)
                        ])
                  : Text('sbdx')));
}

```