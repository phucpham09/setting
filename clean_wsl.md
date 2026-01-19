## Dọn dẹp Docker/WSL

1. Kiểm tra dung lượng Docker trước khi xóa:

   ```bash
   docker system df
   ```

2. Xóa tất cả image không được dùng:

   ```bash
   docker image prune -a
   ```

3. Tắt WSL:

   ```bash
   wsl --shutdown
   ```

4. Giảm dung lượng file đĩa WSL (PowerShell chạy với quyền admin):
   ```powershell
   diskpart
   select vdisk file="C:\Users\phucpham\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu_79rhkp1fndgsc\LocalState\ext4.vhdx"
   attach vdisk readonly
   compact vdisk
   detach vdisk
   exit
   ```

## Dọn dẹp npm cache
1. Xóa npm cache bằng Powershell
```bash
npm cache clean --force
```
