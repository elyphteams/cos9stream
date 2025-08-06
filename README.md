# Apache HTTPD Penetration Testing dan Hardening Scripts
## CentOS Stream 9

Script komprehensif untuk penetration testing dan hardening Apache HTTPD di CentOS Stream 9.

## 📦 File yang Tersedia

### 1. `apache_pentest_hardening.sh`
Script utama untuk hardening Apache HTTPD yang mencakup:
- ✅ Security scanning dan assessment
- ✅ Hardening konfigurasi Apache
- ✅ Setup security headers
- ✅ Konfigurasi SSL/TLS yang aman
- ✅ Install dan konfigurasi ModSecurity
- ✅ Setup DDoS protection (mod_evasive)
- ✅ Konfigurasi firewall
- ✅ Setup monitoring system
- ✅ Generate security report

### 2. `apache_pentest_tools.sh`
Script untuk install tools penetration testing tambahan:
- ✅ Nikto (web vulnerability scanner)
- ✅ Dirb (directory enumeration)
- ✅ Nmap (network scanner)
- ✅ SQLMap (SQL injection testing)
- ✅ Hydra (brute force tool)
- ✅ Automated testing scripts
- ✅ Advanced monitoring system

### 3. `apache_security_config.conf`
File konfigurasi keamanan Apache yang komprehensif:
- ✅ Security headers
- ✅ SSL/TLS hardening
- ✅ ModSecurity rules
- ✅ Rate limiting
- ✅ File type restrictions
- ✅ Performance optimizations

### 4. `USAGE_GUIDE.md`
Panduan lengkap penggunaan dalam bahasa Indonesia

## 🚀 Cara Penggunaan

### Quick Start
```bash
# 1. Berikan permission execute
chmod +x apache_pentest_hardening.sh apache_pentest_tools.sh

# 2. Jalankan script hardening (harus sebagai root)
sudo ./apache_pentest_hardening.sh

# 3. Install tools penetration testing
sudo ./apache_pentest_tools.sh
```

### Prasyarat
- CentOS Stream 9
- Root access
- Apache HTTPD terinstall
- Koneksi internet

## 🛡️ Fitur Keamanan

### Security Headers
- X-Content-Type-Options: Prevent MIME type sniffing
- X-Frame-Options: Prevent clickjacking
- X-XSS-Protection: Enable XSS protection
- Content-Security-Policy: Control resource loading
- Strict-Transport-Security: Force HTTPS
- Referrer-Policy: Control referrer information

### SSL/TLS Hardening
- Disable SSLv2, SSLv3, TLSv1.0, TLSv1.1
- Enable modern cipher suites
- Enable HSTS
- Enable OCSP Stapling

### ModSecurity Protection
- SQL Injection protection
- XSS protection
- Directory traversal protection
- File upload protection

### DDoS Protection
- Rate limiting dengan mod_evasive
- Request throttling
- Brute force protection

## 📊 Monitoring System

### Basic Monitoring
- Berjalan setiap 5 menit
- Check Apache status
- Monitor suspicious activities
- Log security events

### Advanced Monitoring
- Berjalan setiap 2 menit
- Brute force detection
- SQL injection attempts
- XSS attempts
- Directory traversal attempts
- High traffic detection
- Suspicious user agents

### Alerting
- Email notifications
- Slack notifications
- Log-based alerting

## 🔍 Testing Tools

Setelah menjalankan script, tools berikut tersedia di `/opt/apache_pentest/`:

```bash
# Nikto vulnerability scanner
/opt/apache_pentest/nikto_scan.sh [target]

# Directory enumeration
/opt/apache_pentest/dir_enum.sh [target]

# SSL/TLS testing
/opt/apache_pentest/ssl_test.sh [target]

# Basic vulnerability scan
/opt/apache_pentest/vuln_scan.sh [target]

# Performance testing
/opt/apache_pentest/performance_test.sh [target]

# Run all tests
/opt/apache_pentest/run_all_tests.sh [target]
```

## 📁 Struktur Direktori

```
/opt/apache_pentest/
├── nikto_scan.sh          # Nikto vulnerability scanner
├── dir_enum.sh            # Directory enumeration
├── ssl_test.sh            # SSL/TLS testing
├── vuln_scan.sh           # Basic vulnerability scan
├── performance_test.sh    # Performance testing
├── run_all_tests.sh       # Run all tests
├── advanced_monitor.sh    # Advanced monitoring
├── monitor_config.conf    # Monitoring configuration
├── README.md              # Documentation
└── reports/               # Test reports directory
```

## 📋 Security Checklist

### Pre-Deployment
- [ ] Apache version is up to date
- [ ] All security patches applied
- [ ] SSL/TLS properly configured
- [ ] Security headers implemented
- [ ] ModSecurity rules active
- [ ] Firewall rules configured
- [ ] Monitoring system active
- [ ] Backup system in place

### Post-Deployment
- [ ] All tests passing
- [ ] No critical vulnerabilities found
- [ ] Performance within acceptable limits
- [ ] Monitoring alerts configured
- [ ] Documentation updated
- [ ] Team trained on new security measures

## 🔧 Troubleshooting

### Common Issues
1. **Apache tidak start**: Check configuration dengan `httpd -t`
2. **ModSecurity issues**: Check logs di `/var/log/httpd/error_log`
3. **SSL/TLS issues**: Test dengan `openssl s_client`
4. **Firewall issues**: Check dengan `firewall-cmd --list-all`
5. **Monitoring issues**: Check service status dan logs

### Log Files
- `/var/log/httpd/access_log` - Apache access log
- `/var/log/httpd/error_log` - Apache error log
- `/var/log/apache_security.log` - Security monitoring log
- `/var/log/apache_advanced_monitor.log` - Advanced monitoring log

## 📖 Dokumentasi Lengkap

Lihat `USAGE_GUIDE.md` untuk panduan lengkap penggunaan dalam bahasa Indonesia.

## ⚠️ Disclaimer

Script ini dibuat untuk tujuan edukasi dan testing keamanan. Pastikan untuk:
- Mendapatkan izin sebelum melakukan testing
- Mengikuti kebijakan keamanan organisasi
- Tidak menyalahgunakan tools untuk aktivitas ilegal
- Melaporkan vulnerability yang ditemukan secara bertanggung jawab

## 📝 License

Script ini dibuat untuk tujuan edukasi dan testing keamanan. Pengguna bertanggung jawab penuh atas penggunaan script ini dan harus mematuhi semua hukum dan regulasi yang berlaku.
