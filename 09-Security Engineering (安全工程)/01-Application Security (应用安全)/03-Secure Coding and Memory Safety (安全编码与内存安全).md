---
study_stage: backlog
review_due:
tags: [topic/resource-management, topic/security]
---

> [!abstract] 本篇要点
> 安全编码要求数据在解析、验证、使用和释放的整个生命周期中遵守明确边界。

# 信任边界与输入路径

来自网络、文件、数据库、环境变量、消息队列和模型输出的数据都可能不可信。验证应发生在系统边界，并将原始输入转换成已经满足业务约束的内部类型。

验证至少覆盖长度、编码、范围、枚举值、资源消耗与字段关系。能解析 JSON 不代表数据合法；通过正则也不代表后续 SQL、Shell 或路径操作安全。

# C++ 内存与整数风险

- 优先使用 RAII 和拥有明确所有权的类型，避免裸 new/delete。
- 对长度、偏移和容量运算检查溢出，再进行分配或拷贝。
- 使用 span、容器和迭代器表达范围，但仍要保证底层生命周期。
- 不从不可信长度直接分配巨量内存；设置协议级上限。
- 编译阶段开启合理警告，测试阶段使用 ASan、UBSan、静态分析与 fuzzing。

~~~cpp
std::optional<std::string> read_frame(std::span<const std::byte> input) {
    if (input.size() < 4) return std::nullopt;
    const auto length = decode_u32(input.first<4>());
    if (length > kMaxFrame || length > input.size() - 4) return std::nullopt;
    return decode_text(input.subspan(4, length));
}
~~~

代码是接口示意，`decode_u32`、`decode_text` 和 `kMaxFrame` 需由具体协议实现，不能直接编译使用。它先比较上限与剩余长度，再切片；真实协议还要处理字节序、编码、认证和增量读取。

这里的 `std::span` **不拥有**输入内存：若调用方销毁底层 buffer，span 立即悬空。`decode_text` 还需明确是否复制数据、如何处理非法编码；如果它返回 view，调用方必须继续保证源 buffer 存活。安全设计既要检查边界，也要把所有权写进接口契约。

# 注入与危险能力

参数化 SQL 防止输入改变 SQL 结构，但不能替代授权。调用 Shell 时优先使用参数数组和专用 API。文件路径要规范化并限制在允许根目录内，防止路径穿越与符号链接绕过。

反序列化、正则、压缩包和图片解码都可能触发高 CPU、深递归或超大展开；安全边界包含资源预算，而不只是内容正确性。

# 解析器与资源消耗防线

解析分两步：先限制字节数、嵌套深度、字段数和解压后大小，再解释业务语义。整数计算按“校验上限 → 检查加乘溢出 → 分配 → 拷贝”执行；仅把长度改成无符号类型仍可能回绕。压缩包、正则、图片和递归格式还要限制 CPU、墙钟时间和展开比例。

模糊测试以协议不变量为 oracle：任意输入不得崩溃、越界或无限运行；成功解析后重新编码应保持语义；最小失败样本进入回归集。C++ 分别运行 ASan/UBSan、TSan 与静态分析，release 配置也要测试，不能把 sanitizer 无报告当作安全证明。

跨语言 FFI 是额外边界：明确 buffer 所有权、长度、编码、异常/错误码和回调生命周期。Go/Python 的内存安全不能保护错误的 C ABI。

练习可以从一个长度前缀协议开始：构造长度为 0、头部截断、宣称长度大于剩余字节、接近最大整数、重复帧和非法 UTF-8 的输入；用 ASan/UBSan 运行回归与 fuzz target。目标不是证明“绝对安全”，而是让每类失败稳定地返回错误且不分配超额内存。

参考：[SEI CERT C++ Coding Standard](https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88046682)、[LLVM LibFuzzer](https://llvm.org/docs/LibFuzzer.html)。

# 失败与验证

安全失败应返回稳定错误码，日志保存 request ID 和分类，但不回显密钥、栈地址或内部 SQL。对解析器与协议边界编写属性测试或 fuzz target，覆盖空输入、截断、超长、重复字段和随机字节。

**参考资料：** [OWASP Top 10:2025](https://top10.owasp.org/2025/)

## 可运行的长度前缀模型

下面仅演示完整缓冲区上的字节边界：四字节无符号大端长度，最多 8 字节，返回复制的 payload；本例不校验 UTF-8、认证或多帧，尾随数据视为错误。它不是 TCP 流读取器：真实流需循环累积，区分暂时不足与 EOF，并另设超时和总预算。

```python
def frame(data):
    if len(data) < 4:
        return None
    n = int.from_bytes(data[:4], "big")
    if n > 8 or n != len(data) - 4:
        return None
    return bytes(data[4:])

assert frame(b"\x00\x00\x00\x00") == b""
assert frame(b"\x00\x00\x00\x03abc") == b"abc"
assert frame(b"\x00\x00\x00") is None
assert frame(b"\x00\x00\x00\x03ab") is None
assert frame(b"\xff\xff\xff\xff") is None
assert frame(b"\x00\x00\x00\x01ab") is None
print("帧边界正例和反例通过")
```

上面的 Python 不会模拟 C++ 的固定宽度整数溢出或悬空引用；C++ 检查剩余长度时先确认头部存在，再比较 `length <= size - header_size`，避免先计算 `header_size + length` 溢出。`span` 的范围表达不自动检查所有访问，也不延长底层存活时间。

命令参数数组只避免 shell 解释，并不能防止目标程序把用户输入解释为选项或危险文件名；按程序语义验证、必要时使用该程序支持的 `--`。路径先规范化再检查也可能遇到符号链接和检查/使用竞态；高风险场景使用受限目录句柄和平台支持的安全打开机制，而非仅依赖字符串前缀。

# 考察题目

## 1. 动手题

对一个带用户输入的 SQL/命令调用写注入测试，再改参数化调用；C++ 版本补长度边界测试。

> [!note]- 验收要点
> SQL 参数被当作值而非 SQL 结构；命令参数还须检查目标程序的选项和语义。越界/溢出路径明确拒绝，保留回归用例。

## 2. 机制追问

输入经过 JSON 解析，为什么仍不能直接拼入 SQL 或命令？

> [!note]- 参考答案
> 解析仅保证语法，不保证业务合法或安全；使用参数化查询、参数列表和长度/范围校验，C++ 还需处理越界与整数溢出。
