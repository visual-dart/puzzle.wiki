```xm;
<!DOCTYPE xml>
<D:Page xmlns:D="https://github.com/miao17game/xdml/wiki/xdml" xmlns:Flutter="https://github.com/flutter/flutter/wiki" path="./demo.dart" class="MyApp">
    <D:Reference>
        <D:Library name="mogician.example.demo"></D:Library>
        <D:Package name="flutter/material.dart"></D:Package>
    </D:Reference>
    <MaterialApp title="{{ this.titleText }}">
        <Scaffold slot="home">
            <AppBar slot="appBar">
                <Text slot="title">{{ 'Welcome to Flutter' + ' ' + this._platformVersion }}</Text>
            </AppBar>
            <Center slot="body">
                <Text slot="child">{{ a['b'] + '2#232#' }}</Text>
            </Center>
        </Scaffold>
    </MaterialApp>
</D:Page>
```