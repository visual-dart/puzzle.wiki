```xml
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
    <MaterialApp bind:title="titleText">
        <Scaffold x:slot="home">
            <AppBar x:slot="appBar">
                <Text x:slot="title">{{ 'Welcome to Flutter' + ' ' + _platformVersion }}</Text>
            </AppBar>
            <Column x:slot="body">
                <x:NodeList
                        x:slot="children"
                        type="Widget">
                    <Text>{{ a['b'] + '2#232#' }}</Text>
                    <Text>{{ a['b'] + '2#242#' }}</Text>
                    <Text>{{ a['b'] + '2#252#' }}</Text>
                </x:NodeList>
            </Column>
        </Scaffold>
    </MaterialApp>
</x:Page>
```