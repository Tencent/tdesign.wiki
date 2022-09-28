# 桌面端组件库浏览器兼容性说明

TDesign 桌面端 Vue、Vue3 和 React 三个组件库实现版本浏览器兼容性如下：
| [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/edge/edge_48x48.png" alt="IE / Edge" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/> IE / Edge | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" alt="Firefox" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Firefox | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" alt="Chrome" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Chrome | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/safari/safari_48x48.png" alt="Safari" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Safari |
| --- | --- | --- | --- |
| Edge >=91 | Firefox >=83 | Chrome >=91 | Safari >=14.1 |

影响兼容性的因素：

- [Form 组件](https://github.com/Tencent/tdesign-common/blob/develop/style/web/components/form/_index.less#L181)使用了 [Flexbox gap](https://caniuse.com/flexbox-gap) 特性
- [Loading 组件](https://github.com/Tencent/tdesign-common/blob/develop/style/web/components/loading/_index.less#L96)使用了 [Conical Gradients](https://caniuse.com/css-conic-gradients) 特性
- [Table 组件](https://github.com/Tencent/tdesign-common/blob/develop/style/web/components/table/_index.less#L724)/[Datepicker 组件](https://github.com/Tencent/tdesign-common/blob/develop/style/web/components/date-picker/_index.less#L119)使用了 [CSS position:sticky](https://caniuse.com/?search=sticky) 特性


# 移动端组件库浏览器兼容性说明

## Browsers support

| [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" alt="Firefox" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Firefox | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" alt="Chrome" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Chrome | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/safari-ios/safari-ios_48x48.png" alt="iOS Safari" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/> iOS Safari| [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/samsung-internet/samsung-internet_48x48.png" alt="Samsung" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Samsung | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/opera/opera_48x48.png" alt="Opera" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Opera |[<img src="https://user-images.githubusercontent.com/51158141/189169679-71e045f6-9b9b-4baf-8b9f-e045a40216f5.png" alt="Android Browser" width="24px" height="24px" />]()<br/>Android Browser|
| --------- | --------- | --------- | --------- | --------- |--------- |
| Firefox >=104| Chrome >=105| iOS Safari >=12.2| Samsung >=10.2 | Opera >=64 | Android Browser >=105 |


影响兼容性的因素
- [Loading](https://github.com/Tencent/tdesign-common/blob/develop/style/mobile/components/loading/_index.less) 组件使用了 [Conical Gradients](https://caniuse.com/css-conic-gradients) 特性
- [Message](https://github.com/Tencent/tdesign-common/blob/develop/style/mobile/components/message/_index.less)、 [SwipeCell](https://github.com/Tencent/tdesign-common/blob/develop/style/mobile/components/swipe-cell/_index.less)、 [TabBar](https://github.com/Tencent/tdesign-common/blob/develop/style/mobile/components/tab-bar/_index.less)、 [Toast](https://github.com/Tencent/tdesign-common/blob/develop/style/mobile/components/toast/_index.less) 、 [ActionSheet](https://github.com/Tencent/tdesign-mobile-vue/blob/develop/src/action-sheet/menu-grid.vue)、[PullDownRefresh](https://github.com/Tencent/tdesign-mobile-vue/blob/develop/src/pull-down-refresh/pull-down-refresh.vue) 、[Loading](https://github.com/Tencent/tdesign-mobile-vue/blob/develop/src/loading/loading.vue)、  [Picker](https://github.com/Tencent/tdesign-mobile-vue/blob/develop/src/picker/picker.class.ts) 、[Sticky](https://github.com/Tencent/tdesign-mobile-vue/blob/develop/src/sticky/sticky.vue) 组件使用了[3D Transforms](https://caniuse.com/transforms3d) 特性
