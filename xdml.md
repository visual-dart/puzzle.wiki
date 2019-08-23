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
        <AppBar x:slot="appBar">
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
                    bind:mainAxisAlignment="MainAxisAlignment.center">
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