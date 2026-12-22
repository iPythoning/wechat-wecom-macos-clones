# WeChat / WeCom macOS Clones Skill

<!-- bmc:front -->
<p align="center"><a href="https://buymeacoffee.com/dayongfan"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=dayongfan&amp;button_colour=FFDD00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff" alt="Buy me a coffee"></a></p>
<!-- /bmc:front -->

This repository contains a Codex/Claude-style skill for creating, repairing, and validating local macOS clone apps for WeChat and WeCom/企业微信.

The skill captures a real debugging path:

- Automator shell launchers may fail because the original app exits or focuses the existing instance.
- Full app-bundle copies with distinct bundle ids usually work for WeChat.
- WeCom may still collide after login unless its internal `WeWorkMac` identity is isolated with a same-length replacement such as `WeWorkM2c`.
- Validation must use process paths, bundle ids, containers, signing, and GUI state rather than assuming success from a window appearing.

<!-- bmc:middle -->
<p align="center"><a href="https://buymeacoffee.com/dayongfan"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=dayongfan&amp;button_colour=FFDD00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff" alt="Buy me a coffee"></a></p>
<!-- /bmc:middle -->

## Install

Copy `skills/wechat-wecom-macos-clones` into your local skills directory, or install it from ClawHub when published.

## Trigger Examples

- `给我做一个企业微信分身，原版登录会被挤掉`
- `Mac 微信双开失败，Automator 没生效，帮我修好`
- `WeCom clone opens but logging in one account kicks out the other`

## Safety

This skill is local-only. It does not download third-party multi-open tools, does not modify the original apps in `/Applications`, and does not bypass service-side account policy.

<!-- bmc:end -->
<p align="center"><a href="https://buymeacoffee.com/dayongfan"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=dayongfan&amp;button_colour=FFDD00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff" alt="Buy me a coffee"></a></p>
<!-- /bmc:end -->

## License

MIT with an additional No-Claude restriction. See [LICENSE](LICENSE). Versions published before this change remain available under the MIT License.
