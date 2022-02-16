# 桌面端组件库浏览器兼容性说明

TDesign 桌面端 Vue、Vue3 和 React 三个组件库实现版本浏览器兼容性如下：
| [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/edge/edge_48x48.png" alt="IE / Edge" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/> IE / Edge | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" alt="Firefox" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Firefox | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" alt="Chrome" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Chrome | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/safari/safari_48x48.png" alt="Safari" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Safari |
| --- | --- | --- | --- |
| Edge >=84 | Firefox >=83 | Chrome >=84 | Safari >=14.1 |

影响兼容性的因素：

- [Form 组件](https://github.com/Tencent/tdesign-common/blob/develop/style/web/components/form/_index.less#L181)使用了 [Flexbox gap](https://caniuse.com/flexbox-gap) 特性
- [Loading 组件](https://github.com/Tencent/tdesign-common/blob/develop/style/web/components/loading/_index.less#L96)使用了 [Conical Gradients](https://caniuse.com/css-conic-gradients) 特性