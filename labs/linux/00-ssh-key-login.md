# Lab 00: Đăng nhập SSH bằng key

## 1. Mục tiêu

Kết nối từ máy CachyOS vào Ubuntu Server (VM) bằng SSH key, tắt đăng nhập bằng mật khẩu, tắt đăng nhập root và đổi port SSH sang 2222.

## 2. Môi trường

| Thành phần | Thông tin |
|---|---|
| Máy cá nhân (host) | CachyOS Linux |
| Máy chủ (VM) | Ubuntu Server 26.04.1 |
| Ảo hóa | KVM/QEMU, quản lý bằng libvirt (virt-manager, virsh) |
| IP máy chủ | 192.168.122.21 |
| User trên server | duy |
| SSH port | 22 lúc đầu, đổi sang 2222 ở bước 5 |

```text
CachyOS (client)  --- SSH ---> Ubuntu Server (VM)
                               192.168.122.21, user duy
```

## 3. Kiểm tra VM và kết nối

```bash

virsh -c qemu:///system list --all
ping -c 3 192.168.122.21
ssh duy@192.168.122.21
```

Kết quả: <VM đang running, ping thông, đăng nhập được bằng mật khẩu>

## 4. Tạo SSH key và copy lên server

Tạo cặp khóa Ed25519 trên host:

```bash
ssh-keygen -t ed25519 -C "world"
```

- `-t ed25519`: chọn thuật toán Ed25519.
- `-C "world"`: ghi chú để nhận biết key.
- Passphrase: <đã đặt / không đặt>

Hai file được tạo trong `~/.ssh/`:

| File | Chức năng |
|---|---|
| `id_ed25519` | Khóa riêng tư, giữ trên host, không chia sẻ |
| `id_ed25519.pub` | Khóa công khai, đặt lên server |

Copy khóa công khai lên server (lúc này server còn dùng port 22):

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub duy@192.168.122.170
```

Lệnh này thêm khóa vào `/home/duy/.ssh/authorized_keys` trên server. Kiểm tra quyền trên server:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Thử đăng nhập bằng key:

```bash
ssh -i ~/.ssh/id_ed25519 duy@192.168.122.21
```

Kết quả: <đăng nhập được mà không hỏi mật khẩu tài khoản>

## 5. Cấu hình lại SSH trên server

Giữ nguyên một phiên SSH đang mở trong lúc sửa, để nếu cấu hình sai vẫn còn đường vào sửa lại.

```bash
sudo nano /etc/ssh/sshd_config
```

Các dòng đã đặt:
```text
Port 2222
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin no
```

Kiểm tra cú pháp rồi áp dụng:

```bash
sudo sshd -t
<lệnh bạn đã dùng để áp dụng, ví dụ sudo systemctl restart ssh>
```

Kiểm tra cấu hình thực tế đang chạy:

```bash
sudo sshd -T | grep -E '^(port|passwordauthentication|pubkeyauthentication|permitrootlogin)'
```

```text
port 2222
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin no
```

## 6. Lỗi gặp và cách sửa

**Lỗi 1: <mô tả ngắn>**
- Triệu chứng: <thấy gì>
- Cách tìm nguyên nhân: <lệnh hoặc log đã dùng>
- Nguyên nhân: <...>
- Cách sửa: <...>

(Nếu không gặp lỗi, ghi: Không gặp lỗi đáng kể.)

## 7. Kiểm tra kết quả

**Kiểm tra 1: đăng nhập bằng key ở port mới**

```bash
ssh -p 2222 -i ~/.ssh/id_ed25519 duy@192.168.122.21
```

Kết quả: <đăng nhập thành công>

**Kiểm tra 2: thử đăng nhập bằng mật khẩu**

```bash
ssh -p 2222 -o PubkeyAuthentication=no duy@192.168.122.21
```

```text
<duy@192.168.122.21: Permission denied (publickey).>
```

**Kiểm tra 3: thử đăng nhập root**

```bash
ssh -p 2222 -i ~/.ssh/id_ed25519 root@192.168.122.21
```

```text
<root@192.168.122.21: Permission denied (publickey).>
```

## 8. Rút ra

- SSH key gồm khóa riêng (nằm trên host) và khóa công khai (nằm trong `authorized_keys` trên server). Server dùng khóa công khai để kiểm tra người đăng nhập có giữ khóa riêng không.
- Vì sao tắt đăng nhập bằng mật khẩu: mật khẩu có thể bị dò (brute force) qua mạng, còn khóa riêng nằm trên máy mình và không đi qua mạng.
- Quyền của `.ssh` và `authorized_keys` ảnh hưởng đến việc server có chấp nhận key hay không.
- `sshd -t` kiểm tra cú pháp, `sshd -T` xem cấu hình thực tế đang áp dụng.
- Luôn giữ một phiên SSH cũ mở và thử phiên mới trước khi đóng, để tránh tự khóa mình khỏi server.

