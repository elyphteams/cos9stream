# Apache HTTPD Penetration Testing dan Hardening Guide
## CentOS Stream 9

### 📋 Daftar Isi
1. [Prasyarat](#prasyarat)
2. [Instalasi](#instalasi)
3. [Penggunaan Script](#penggunaan-script)
4. [Konfigurasi Keamanan](#konfigurasi-keamanan)
5. [Monitoring dan Alerting](#monitoring-dan-alerting)
6. [Testing Tools](#testing-tools)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## 🚀 Prasyarat

### Sistem Requirements
- CentOS Stream 9
- Root access
- Apache HTTPD terinstall
- Koneksi internet untuk download tools

### Install Apache HTTPD (jika belum)
```bash
# Update sistem
dnf update -y

# Install Apache dan modul SSL
dnf install -y httpd mod_ssl

# Enable dan start Apache
systemctl enable httpd
systemctl start httpd

# Enable firewall untuk HTTP/HTTPS
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```

---

## 📦 Instalasi

### 1. Download dan Setup Scripts
```bash
# Clone atau download scripts
cd /opt
git clone <repository-url> apache-security-tools
cd apache-security-tools

# Berikan permission execute
chmod +x apache_pentest_hardening.sh
chmod +x apache_pentest_tools.sh
```

### 2. Jalankan Script Hardening
```bash
# Jalankan script hardening utama
./apache_pentest_hardening.sh
```

### 3. Install Tools Penetration Testing
```bash
# Jalankan script untuk install tools tambahan
./apache_pentest_tools.sh
```

---

## 🔧 Penggunaan Script

### Script Hardening Utama (`apache_pentest_hardening.sh`)

Script ini akan melakukan:
- ✅ Backup konfigurasi Apache
- ✅ Security scanning dan assessment
- ✅ Hardening konfigurasi Apache
- ✅ Setup security headers
- ✅ Konfigurasi SSL/TLS
- ✅ Setup firewall rules
- ✅ Install security modules (mod_security, mod_evasive)
- ✅ Setup monitoring system
- ✅ Generate security report

**Cara menjalankan:**
```bash
sudo ./apache_pentest_hardening.sh
```

### Script Tools Penetration Testing (`apache_pentest_tools.sh`)

Script ini akan menginstall:
- ✅ Nikto (web vulnerability scanner)
- ✅ Dirb (directory enumeration)
- ✅ Nmap (network scanner)
- ✅ SQLMap (SQL injection testing)
- ✅ Hydra (brute force tool)
- ✅ Dan tools security lainnya

**Cara menjalankan:**
```bash
sudo ./apache_pentest_tools.sh
```

---

## 🛡️ Konfigurasi Keamanan

### 1. Security Headers
Script akan mengatur security headers berikut:
```apache
# X-Content-Type-Options: Prevent MIME type sniffing
# X-Frame-Options: Prevent clickjacking
# X-XSS-Protection: Enable XSS protection
# Content-Security-Policy: Control resource loading
# Strict-Transport-Security: Force HTTPS
# Referrer-Policy: Control referrer information
```

### 2. SSL/TLS Hardening
- Disable SSLv2, SSLv3, TLSv1.0, TLSv1.1
- Enable modern cipher suites
- Enable HSTS
- Enable OCSP Stapling

### 3. ModSecurity Rules
- SQL Injection protection
- XSS protection
- Directory traversal protection
- File upload protection

### 4. Rate Limiting
- DDoS protection dengan mod_evasive
- Request rate limiting
- Brute force protection

---

## 📊 Monitoring dan Alerting

### 1. Basic Monitoring
Script akan membuat monitoring system yang berjalan setiap 5 menit:
```bash
# Check status monitoring
systemctl status apache-monitor.timer

# View monitoring logs
tail -f /var/log/apache_security.log
```

### 2. Advanced Monitoring
Monitoring lanjutan berjalan setiap 2 menit:
```bash
# Check advanced monitoring
systemctl status apache-advanced-monitor.timer

# View advanced monitoring logs
tail -f /var/log/apache_advanced_monitor.log
```

### 3. Konfigurasi Alerting
Edit file `/opt/apache_pentest/monitor_config.conf`:
```bash
# Enable email notifications
EMAIL_ENABLED=true
EMAIL_RECIPIENT="admin@yourdomain.com"

# Enable Slack notifications
SLACK_ENABLED=true
SLACK_WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
```

---

## 🔍 Testing Tools

### 1. Nikto Scanner
```bash
# Scan target dengan Nikto
/opt/apache_pentest/nikto_scan.sh your-target.com

# Atau scan localhost
/opt/apache_pentest/nikto_scan.sh localhost
```

### 2. Directory Enumeration
```bash
# Enumerate directories
/opt/apache_pentest/dir_enum.sh your-target.com
```

### 3. SSL/TLS Testing
```bash
# Test SSL/TLS configuration
/opt/apache_pentest/ssl_test.sh your-target.com
```

### 4. Vulnerability Scanning
```bash
# Basic vulnerability scan
/opt/apache_pentest/vuln_scan.sh your-target.com
```

### 5. Performance Testing
```bash
# Test performance
/opt/apache_pentest/performance_test.sh your-target.com
```

### 6. Comprehensive Testing
```bash
# Run all tests
/opt/apache_pentest/run_all_tests.sh your-target.com
```

---

## 📁 Struktur File dan Direktori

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
    ├── nikto_scan_*.txt
    ├── dir_enum_*.txt
    ├── ssl_test_*.txt
    ├── vuln_scan_*.txt
    └── performance_test_*.txt
```

---

## 🔧 Troubleshooting

### 1. Apache Tidak Start
```bash
# Check Apache configuration
httpd -t

# Check Apache status
systemctl status httpd

# View error logs
tail -f /var/log/httpd/error_log
```

### 2. ModSecurity Issues
```bash
# Check if mod_security is loaded
httpd -M | grep security

# Check mod_security logs
tail -f /var/log/httpd/error_log | grep mod_security
```

### 3. SSL/TLS Issues
```bash
# Test SSL configuration
openssl s_client -connect localhost:443 -servername localhost

# Check SSL certificate
openssl x509 -in /etc/pki/tls/certs/localhost.crt -text -noout
```

### 4. Firewall Issues
```bash
# Check firewall status
firewall-cmd --list-all

# Check if ports are open
netstat -tlnp | grep -E ':80|:443'
```

### 5. Monitoring Issues
```bash
# Check monitoring services
systemctl status apache-monitor.timer
systemctl status apache-advanced-monitor.timer

# Check monitoring logs
tail -f /var/log/apache_security.log
tail -f /var/log/apache_advanced_monitor.log
```

---

## 📋 Best Practices

### 1. Regular Maintenance
- ✅ Update sistem secara berkala
- ✅ Update Apache dan modul-modulnya
- ✅ Review security logs setiap hari
- ✅ Backup konfigurasi secara berkala
- ✅ Test security measures secara berkala

### 2. Security Monitoring
- ✅ Monitor access logs untuk suspicious activities
- ✅ Set up alerting untuk security events
- ✅ Regular vulnerability scanning
- ✅ Monitor SSL certificate expiration
- ✅ Check for unauthorized file changes

### 3. Configuration Management
- ✅ Use version control untuk konfigurasi
- ✅ Document semua perubahan
- ✅ Test konfigurasi sebelum production
- ✅ Keep backup dari konfigurasi yang bekerja
- ✅ Regular security audits

### 4. Performance Optimization
- ✅ Monitor resource usage
- ✅ Optimize Apache configuration
- ✅ Use caching mechanisms
- ✅ Monitor response times
- ✅ Regular performance testing

---

## 🚨 Security Checklist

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

### Regular Maintenance
- [ ] Weekly security scans
- [ ] Monthly configuration reviews
- [ ] Quarterly security audits
- [ ] Annual penetration testing
- [ ] Regular backup testing
- [ ] Update security tools

---

## 📞 Support dan Kontak

Jika mengalami masalah atau membutuhkan bantuan:

1. **Check logs**: Semua log tersimpan di `/var/log/`
2. **Review documentation**: Lihat `/opt/apache_pentest/README.md`
3. **Run diagnostics**: Gunakan script testing yang tersedia
4. **Check system status**: Monitor semua services yang berjalan

### Log Files Penting
- `/var/log/httpd/access_log` - Apache access log
- `/var/log/httpd/error_log` - Apache error log
- `/var/log/apache_security.log` - Security monitoring log
- `/var/log/apache_advanced_monitor.log` - Advanced monitoring log
- `/var/log/mod_evasive/` - DDoS protection logs

---

## 📝 License

Script ini dibuat untuk tujuan edukasi dan testing keamanan. Pastikan untuk:
- ✅ Mendapatkan izin sebelum melakukan testing
- ✅ Mengikuti kebijakan keamanan organisasi
- ✅ Tidak menyalahgunakan tools untuk aktivitas ilegal
- ✅ Melaporkan vulnerability yang ditemukan secara bertanggung jawab

---

**⚠️ Disclaimer**: Script ini dibuat untuk tujuan keamanan dan testing. Pengguna bertanggung jawab penuh atas penggunaan script ini dan harus mematuhi semua hukum dan regulasi yang berlaku.