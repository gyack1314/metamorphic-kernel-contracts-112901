# 算子实现的变形契约编译与证据签收

目标为本地合成算子描述。variants 输入组由 id 标识，允许空组但空组不算覆盖。故意不支持和输出不完整的情况独立给出。relations 对各目标的值进行核实，输出关系适用于满足显式前提且覆盖返回完整的场景。 sum-by-group 每组独立求和。shared 代表跨组引用同一输入身份。dependent 中的 1 是同一标识的引用；单纯相等的普通数值不判共享。 wrong 始终将输出按数值升序排列。它和两类正常目标使用同一批规则，独立展示真实关系违反。

资料目录 inputs 包含 kernel.contract、cases.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
