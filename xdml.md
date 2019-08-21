```xml
<!DOCTYPE xml>
<xdml:Page 
  xmlns:xdml="https://github.com/miao17game/xdml/wiki/xdml" 
  xmlns:flutter="https://github.com/flutter/flutter/wiki" 
  path="./demo.dart" 
  class="MyApp"
>
    <xdml:Reference>
        <xdml:Library name="mogician.example.demo"></xdml:Library>
        <xdml:Package name="flutter/material.dart"></xdml:Package>
    </xdml:Reference>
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
</xdml:Page>
```