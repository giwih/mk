# MT6785 (LineageOS 24.0) + KernelSU-Next GitHub Actions

Репозиторий для сборки ядра `LineageOS/android_kernel_xiaomi_mt6785` (ветка `lineage-24.0`, Linux `4.19.325`) в GitHub Actions.

## Ветки репозитория

- **`main`** — последняя версия **KernelSU-Next (`legacy` / `v3.x`, `Hook mode: Manual`)** с адаптированными ручными хуками (`patches/mt6785-ksu-manual-hooks.patch`).
- **`susfs`** — **KernelSU-Next `v1.1.1` + SUSFS `v1.5.5` (`kernel-4.19`)** с адаптированными патчами без конфликтов.

## Как запустить сборку

1. Вкладка **Actions** → **Build MT6785 Kernel (KernelSU-Next Latest)** → **Run workflow**.
2. Чтобы собрать вариант с **SUSFS**, в окне **Run workflow** выберите ветку **`susfs`** в выпадающем списке **Use workflow from**.
3. После завершения скачайте `.zip` для прошивки (AnyKernel3) из **Artifacts**.
