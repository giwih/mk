# MT6785 (LineageOS 24.0) + KernelSU-Next + SUSFS GitHub Actions

Готовый репозиторий для сборки ядра `LineageOS/android_kernel_xiaomi_mt6785` (ветка `lineage-24.0`, Linux `4.19.325`) с интегрированными **KernelSU-Next (v1.1.1)** и **SUSFS (kernel-4.19)** через GitHub Actions.

## Что уже адаптировано

1. **Адаптированы патчи без конфликтов**:
   - `patches/mt6785-susfs-and-ksu-hooks.patch` — объединённый патч `50_add_susfs_in_kernel-4.19.patch` + ручные хуки KernelSU (`scope_min_manual_hooks_v1.6`) с исправленными конфликтами под бэкпорты `4.19.325` (`fs_context` в `fs/namespace.c`, `fs/exec.c`, `fs/open.c`, `fs/proc/task_mmu.c`, `include/linux/mount.h`, `include/linux/sched.h`).
   - `patches/10_enable_susfs_for_ksu-next-v1.1.1.patch` — адаптированный патч SUSFS под `KernelSU-Next v1.1.1`.
2. **Non-GKI режим**: отключены `kprobes`-хуки внутри KernelSU-Next и `CONFIG_KSU_SUSFS_SUS_SU`, включены ручные хуки (`CONFIG_KSU_MANUAL_HOOK=y`) и `CONFIG_KSU_SUSFS_HAS_MAGIC_MOUNT=y`.
3. **Упаковка в AnyKernel3**: на выходе создаётся готовый к прошивке `.zip` (включая `Image.gz-dtb` и `dtbo.img`, если собран).

## Как запустить сборку

1. Создайте новый репозиторий на GitHub и запушьте содержимое этой папки:
   ```bash
   git init
   git add .
   git commit -m "Add MT6785 KSU-Next + SUSFS GitHub Actions workflow"
   git branch -M main
   git remote add origin https://github.com/<ВАШ_НИК>/<ВАШ_РЕПО>.git
   git push -u origin main
   ```
2. Откройте вкладку **Actions** → **Build MT6785 Kernel (KernelSU-Next + SUSFS)** → **Run workflow**.
3. При необходимости укажите нужный `defconfig` (по умолчанию `rosemary_defconfig`).
4. После завершения сборки скачайте архив `MT6785-Kernel-KSU-Next-SUSFS` из секции **Artifacts**.
