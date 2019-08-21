```xml
<!DOCTYPE xdml>
<x:Page xmlns:x="https://github.com/miao17game/xdml/wiki/xdml" xmlns:flutter="https://github.com/flutter/flutter/wiki" path="./demo.dart" class="MyApp">
    <x:Reference>
        <x:Package name="flutter/material.dart"></x:Package>
    </x:Reference>
    <MaterialApp title="{{ titleText }}">
        <Scaffold slot="home">
            <AppBar slot="appBar">
                <Text slot="title">{{ 'Welcome to Flutter' + ' ' + _platformVersion }}</Text>
            </AppBar>
            <Center slot="body">
                <Text slot="child">{{ a['b'] + '2#232#' }}</Text>
            </Center>
        </Scaffold>
    </MaterialApp>
</x:Page>
```