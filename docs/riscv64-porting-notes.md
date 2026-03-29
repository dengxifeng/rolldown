# RISC-V 64 (riscv64gc-unknown-linux-gnu) 移植笔记

## 概述

本文档记录了将 rolldown 移植到 `riscv64gc-unknown-linux-gnu` 平台的关键修改和构建步骤。

## 适配要点

### 1. 禁用 mimalloc

mimalloc 目前不支持 RISC-V 架构，需要在两处做排除处理：

**Cargo.toml** (`crates/rolldown_binding/Cargo.toml`)

在 Linux 平台的 mimalloc 依赖条件中排除 riscv64：

```toml
[target.'cfg(all(any(target_os = "linux", target_os = "freebsd"), not(target_arch = "aarch64"), not(target_arch = "riscv64"), not(target_env = "ohos")))'.dependencies]
mimalloc-safe = { workspace = true, features = ["skip_collect_on_exit", "local_dynamic_tls"] }
```

**lib.rs** (`crates/rolldown_binding/src/lib.rs`)

在全局分配器的条件编译中排除 riscv64，使其回退到系统默认分配器：

```rust
#[cfg(all(
  not(target_family = "wasm"),
  not(feature = "default_global_allocator"),
  not(target_env = "ohos"),
  not(target_arch = "riscv64")
))]
#[global_allocator]
static ALLOC: mimalloc_safe::MiMalloc = mimalloc_safe::MiMalloc;
```

### 2. 添加 NAPI 构建目标

在 `packages/rolldown/package.json` 的 `napi.targets` 中添加：

```json
"riscv64gc-unknown-linux-gnu"
```

## 编译

需要在 RISC-V 环境下本地编译（暂无交叉编译 CI 支持）：

```bash
cd packages/rolldown
pnpm install --ignore-scripts
pnpm exec napi build --release \
  --manifest-path ../../crates/rolldown_binding/Cargo.toml \
  --output-dir ./src \
  --platform \
  --package rolldown_binding \
  --js binding.cjs \
  --dts binding.d.cts
```

编译产物为 `src/rolldown-binding.linux-riscv64-gnu.node`。

## 打包与发布

由于尚未合入上游，平台包使用 `@dengxifeng` scope 发布：

```bash
# 生成各平台 npm 目录结构
npx napi create-npms-dirs

# 复制编译产物
cp src/rolldown-binding.linux-riscv64-gnu.node npm/linux-riscv64-gnu/

# 修改包名为个人 scope 并打包
cd npm/linux-riscv64-gnu
sed -i 's|@rolldown/binding-linux-riscv64-gnu|@dengxifeng/binding-linux-riscv64-gnu|' package.json
npm pack
```

## 安装使用

在 RISC-V 机器上使用时，需要配置 `optionalDependencies` 覆盖：

```json
{
  "optionalDependencies": {
    "@rolldown/binding-linux-riscv64-gnu": "npm:@dengxifeng/binding-linux-riscv64-gnu@1.0.0-rc.12"
  }
}
```

## 已知限制

- **内存分配器**：由于 mimalloc 不支持 RISC-V，使用系统默认分配器 (glibc malloc)，可能存在一定性能差异
- **CI 支持**：GitHub Actions 尚无 RISC-V runner，需本地编译
- **Node.js 版本**：要求 `^20.19.0 || >=22.12.0`
