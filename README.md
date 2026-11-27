import os
import pandas as pd
from datetime import datetime

NAMA_FILE = {"users": "users.csv", "hewan": "hewan.csv", "paket": "paket.csv", "kandang": "kandang.csv", "reservasi": "reservasi.csv"}

def bersihkan_layar(): os.system("cls")
def jeda(): input("\nTekan Enter untuk melanjutkan...")

def garis(panjang=60, karakter="-"):
    print(str(karakter) * int(panjang))

def format_rupiah(angka):
    try:
        return f"Rp {int(float(angka)):,}".replace(",", ".")
    except:
        return "Rp 0"

def cek_format_tanggal(teks):
    try:
        datetime.strptime(str(teks).strip(), "%Y-%m-%d")
        return True
    except:
        return False

def hitung_selisih_hari(tgl_awal, tgl_akhir):
    try:
        d1 = datetime.strptime(str(tgl_awal).strip(), "%Y-%m-%d")
        d2 = datetime.strptime(str(tgl_akhir).strip(), "%Y-%m-%d")
        return (d2 - d1).days
    except:
        return 0

def buat_id(prefix, df, kolom):
    if len(df) == 0: return prefix + "001"
    nomor_terbesar = 0
    for i in range(len(df)):
        val = str(df.iloc[i][kolom]).replace(prefix, "").strip()
        try:
            nomor = int(val)
            if nomor > nomor_terbesar: nomor_terbesar = nomor
        except:
            pass
    return f"{prefix}{nomor_terbesar + 1:03d}"

def cari_indeks(df, kolom, nilai):
    for i in range(len(df)):
        if str(df.iloc[i][kolom]).strip().lower() == str(nilai).strip().lower():
            return i
    return -1

def muat_data():
    data = {}
    for kunci, nama in NAMA_FILE.items():
        data[kunci] = pd.read_csv(nama, dtype=str) if os.path.exists(nama) else pd.DataFrame()
    return data

def simpan(data, kunci): data[kunci].to_csv(NAMA_FILE[kunci], index=False)

def kandang_tersedia(data, ukuran, tgl_masuk, tgl_keluar):
    terpakai = []
    hari_ini = datetime.now().strftime("%Y-%m-%d")
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        status = str(r.get("status", "")).lower()
        if status in ["menunggu", "disetujui", "check-in"]:
            id_k = str(r.get("id_kandang", "-")).strip()
            rmasuk = str(r.get("tanggal_masuk", "")).strip()
            rkeluar = str(r.get("tanggal_keluar", "")).strip()
            if status == "check-in" and rkeluar < hari_ini:
                rkeluar = hari_ini
            if tgl_masuk < rkeluar and rmasuk < tgl_keluar:
                terpakai.append(id_k)
    cocok, lain = [], []
    for i in range(len(data["kandang"])):
        k = data["kandang"].iloc[i]
        id_k = str(k.get("id_kandang", "")).strip()
        status_k = str(k.get("status", "")).strip().lower()
        if id_k not in terpakai and status_k != "rusak":
            if str(k.get("ukuran", "")).strip().lower() == str(ukuran).strip().lower():
                cocok.append(k)
            else:
                lain.append(k)
    return pd.DataFrame(cocok) if len(cocok) > 0 else pd.DataFrame(lain)

def tampilkan_reservasi(df):
    if len(df) == 0:
        print("Tidak ada data reservasi.")
        return
    header = f"{'ID':<7} {'Hewan':<7} {'Paket':<7} {'Kandang':<9} {'Masuk':<12} {'Keluar':<12} {'Status':<12} {'Biaya':>14}  {'Bayar'}"
    print(header + "\n" + "-" * len(header))
    for i in range(len(df)):
        b = df.iloc[i]
        biaya = format_rupiah(b.get("total_biaya", 0))
        print(f"{str(b.get('id_reservasi','')):<7} {str(b.get('id_hewan','')):<7} {str(b.get('id_paket','')):<7} {str(b.get('id_kandang','')):<9} {str(b.get('tanggal_masuk','')):<12} {str(b.get('tanggal_keluar','')):<12} {str(b.get('status','')):<12} {biaya:>14}  {str(b.get('status_pembayaran',''))}")

def tampilkan_paket(df):
    if len(df) == 0:
        print("Belum ada paket.")
        return
    header = f"{'ID':<8} {'Nama Paket':<15} {'Tarif/Hari':>14}  {'Fasilitas'}"
    print(header + "\n" + "-" * len(header))
    for i in range(len(df)):
        p = df.iloc[i]
        print(f"{str(p.get('id_paket','')):<8} {str(p.get('nama_paket','')):<15} {format_rupiah(p.get('tarif_per_hari',0)):>14}  {str(p.get('fasilitas',''))}")

def tampilkan_hewan(df):
    if len(df) == 0:
        print("Belum ada data hewan.")
        return
    header = f"{'ID':<8} {'Pemilik':<10} {'Nama':<15} {'Jenis':<12} {'Ukuran':<10} {'Catatan'}"
    print(header + "\n" + "-" * len(header))
    for i in range(len(df)):
        h = df.iloc[i]
        print(f"{str(h.get('id_hewan','')):<8} {str(h.get('id_pemilik','')):<10} {str(h.get('nama','')):<15} {str(h.get('jenis','')):<12} {str(h.get('ukuran','')):<10} {str(h.get('catatan',''))}")

def tampilkan_kandang(df):
    if len(df) == 0:
        print("Belum ada data kandang.")
        return
    header = f"{'ID':<8} {'Kode':<10} {'Ukuran':<10} {'Status'}"
    print(header + "\n" + "-" * len(header))
    for i in range(len(df)):
        k = df.iloc[i]
        print(f"{str(k.get('id_kandang','')):<8} {str(k.get('kode','')):<10} {str(k.get('ukuran','')):<10} {str(k.get('status',''))}")

def tampilkan_users(df):
    if len(df) == 0:
        print("Belum ada data pengguna.")
        return
    header = f"{'ID':<8} {'Nama':<20} {'Username':<15} {'Nomor HP':<15} {'Role'}"
    print(header + "\n" + "-" * len(header))
    for i in range(len(df)):
        u = df.iloc[i]
        print(f"{str(u.get('id_users','')):<8} {str(u.get('nama','')):<20} {str(u.get('username','')):<15} {str(u.get('nomor_hp','')):<15} {str(u.get('role',''))}")

def login(data):
    while True:
        bersihkan_layar()
        print("=== LOGIN SIPAWS ===\n(Ketik 0 pada username untuk kembali ke menu utama)\n")
        username = input("Username : ").strip()
        if username == "0": return None
        password = input("Password : ").strip()
        idx = cari_indeks(data["users"], "username", username)
        if idx == -1:
            print("\nUsername tidak ditemukan! Coba lagi.")
            jeda()
        elif str(data["users"].iloc[idx]["password"]).strip() != password:
            print("\nPassword salah! Coba lagi.")
            jeda()
        else:
            user = data["users"].iloc[idx].to_dict()
            print(f"\nLogin berhasil!\nSelamat datang, {user.get('nama', username)}")
            jeda()
            return user

def tambah_akun(data, role="customer"):
    bersihkan_layar()
    judul = "REGISTRASI CUSTOMER" if role == "customer" else "TAMBAH AKUN PETUGAS"
    print(f"=== {judul} ===")
    nama, username = input("Nama lengkap       : ").strip(), input("Username           : ").strip()
    password, konfirmasi = input("Password           : ").strip(), input("Konfirmasi password: ").strip()
    nomor_hp = input("Nomor HP           : ").strip()
    if not (nama and username and password and nomor_hp):
        print("\nSemua data harus diisi!")
    elif password != konfirmasi:
        print("\nKonfirmasi password tidak sesuai!")
    elif cari_indeks(data["users"], "username", username) != -1:
        print("\nUsername sudah digunakan! Pilih username lain.")
    else:
        id_baru = buat_id("U", data["users"], "id_users")
        baru = {"id_users": id_baru, "nama": nama, "username": username, "password": password, "nomor_hp": nomor_hp, "role": role}
        data["users"] = pd.concat([data["users"], pd.DataFrame([baru])], ignore_index=True)
        simpan(data, "users")
        pesan = f"\nRegistrasi berhasil! ID Customer: {id_baru}\nSilakan login menggunakan akun baru Anda." if role == "customer" else f"\nAkun petugas berhasil dibuat! ID Petugas: {id_baru}"
        print(pesan)
    jeda()
    return data

def registrasi(data): return tambah_akun(data, "customer")
def tambah_akun_petugas(data): return tambah_akun(data, "petugas")

def profil(data, user):
    idx = cari_indeks(data["users"], "id_users", user["id_users"])
    if idx == -1:
        print("Data pengguna tidak ditemukan.")
        jeda()
        return data, user
    while True:
        bersihkan_layar()
        print(f"=== PROFIL PENGGUNA ===\nID      : {user.get('id_users')}\nNama    : {user.get('nama')}\nUsername: {user.get('username')}\nNomor HP: {user.get('nomor_hp')}\nRole    : {user.get('role')}\n")
        print("1. Ubah Nama\n2. Ubah Nomor HP\n3. Ubah Password\n0. Kembali")
        pilih = input("Pilih menu: ").strip()
        if pilih == "1":
            nama = input("Nama baru: ").strip()
            if nama:
                data["users"].at[idx, "nama"] = user["nama"] = nama
                simpan(data, "users")
                print("Nama berhasil diubah.")
            else:
                print("Nama tidak boleh kosong!")
            jeda()
        elif pilih == "2":
            nomor = input("Nomor HP baru: ").strip()
            if nomor:
                data["users"].at[idx, "nomor_hp"] = user["nomor_hp"] = str(nomor)
                simpan(data, "users")
                print("Nomor HP berhasil diubah.")
            else:
                print("Nomor HP tidak boleh kosong!")
            jeda()
        elif pilih == "3":
            pw, konf = input("Password baru          : ").strip(), input("Konfirmasi password baru: ").strip()
            if not pw or pw != konf:
                print("Password tidak boleh kosong dan harus sesuai!")
            else:
                data["users"].at[idx, "password"] = user["password"] = pw
                simpan(data, "users")
                print("Password berhasil diubah.")
            jeda()
        elif pilih == "0": break
        else: print("Pilihan tidak tersedia!"); jeda()
    return data, user

def ubah_password(data, user):
    idx = cari_indeks(data["users"], "id_users", user["id_users"])
    if idx == -1:
        print("Data pengguna tidak ditemukan.")
        jeda()
        return data, user
    bersihkan_layar()
    print("=== UBAH PASSWORD PETUGAS ===")
    pw_lama = input("Password saat ini       : ").strip()
    if pw_lama != str(user.get("password", "")).strip():
        print("\nPassword saat ini salah!")
        jeda()
        return data, user
    pw_baru = input("Password baru           : ").strip()
    konf = input("Konfirmasi password baru: ").strip()
    if not pw_baru or pw_baru != konf:
        print("\nPassword baru tidak boleh kosong dan harus sama dengan konfirmasi!")
    else:
        data["users"].at[idx, "password"] = user["password"] = pw_baru
        simpan(data, "users")
        print("\nPassword berhasil diperbarui!")
    jeda()
    return data, user

def monitoring_hewan(data):
    bersihkan_layar()
    print("=== MONITORING HEWAN YANG DITITIPKAN ===")
    aktif = []
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        if str(r.get("status", "")).lower() == "check-in":
            aktif.append(r)
    if len(aktif) == 0:
        print("Tidak ada hewan yang sedang dititipkan.")
    else:
        header = f"{'ID Hewan':<9} {'Nama':<12} {'Jenis':<10} {'Ukuran':<8} {'Pemilik':<20} {'Kandang':<8} {'Masuk':<12} {'Keluar'}"
        print(header + "\n" + "-" * len(header))
        for r in aktif:
            id_h = str(r["id_hewan"])
            nama_h, jenis_h, ukuran_h, pemilik_h = "-", "-", "-", "-"
            idx_h = cari_indeks(data["hewan"], "id_hewan", id_h)
            if idx_h != -1:
                h = data["hewan"].iloc[idx_h]
                nama_h, jenis_h, ukuran_h = str(h.get("nama", "-")), str(h.get("jenis", "-")), str(h.get("ukuran", "-"))
                idx_u = cari_indeks(data["users"], "id_users", str(h.get("id_pemilik", "-")))
                if idx_u != -1: pemilik_h = str(data["users"].iloc[idx_u].get("nama", "-"))
            print(f"{id_h:<9} {nama_h:<12} {jenis_h:<10} {ukuran_h:<8} {pemilik_h:<20} {str(r.get('id_kandang','-')):<8} {str(r.get('tanggal_masuk','')):<12} {str(r.get('tanggal_keluar',''))}")
    jeda()

def monitoring_kandang(data, jeda_tampil=True):
    bersihkan_layar()
    print("=== MONITORING KANDANG ===")
    kandang_terisi = []
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        if str(r.get("status", "")).lower() == "check-in":
            kandang_terisi.append(str(r.get("id_kandang", "")))
    header = f"{'ID':<8} {'Kode':<8} {'Ukuran':<10} {'Status'}"
    print(header + "\n" + "-" * len(header))
    for i in range(len(data["kandang"])):
        k = data["kandang"].iloc[i]
        idk = str(k.get("id_kandang", ""))
        status = "terisi" if idk in kandang_terisi else "kosong"
        print(f"{idk:<8} {str(k.get('kode', idk)):<8} {str(k.get('ukuran','')):<10} {status}")
    if jeda_tampil: jeda()

def monitoring_reservasi(data):
    bersihkan_layar()
    print("=== MONITORING RESERVASI ===\n1. Reservasi Masuk (Menunggu/Disetujui/Check-in)\n2. Reservasi Selesai\n3. Semua Reservasi\n0. Kembali")
    pilih = input("Pilih: ").strip()
    hasil = []
    if pilih == "1":
        for i in range(len(data["reservasi"])):
            r = data["reservasi"].iloc[i]
            if str(r.get("status", "")).lower() in ["menunggu", "disetujui", "check-in"]: hasil.append(r)
    elif pilih == "2":
        for i in range(len(data["reservasi"])):
            r = data["reservasi"].iloc[i]
            if str(r.get("status", "")).lower() == "selesai": hasil.append(r)
    elif pilih == "3":
        for i in range(len(data["reservasi"])): hasil.append(data["reservasi"].iloc[i])
    elif pilih == "0":
        return
    else:
        print("Pilihan tidak tersedia!")
        jeda()
        return
    print()
    tampilkan_reservasi(pd.DataFrame(hasil))
    jeda()

def laporan_pendapatan(data):
    bersihkan_layar()
    print("=== LAPORAN PENDAPATAN ===")
    try:
        bulan, tahun = int(input("Bulan (1-12): ").strip()), int(input("Tahun (contoh 2026): ").strip())
        if bulan < 1 or bulan > 12:
            print("Bulan harus antara 1 sampai 12!")
            jeda()
            return data
    except:
        print("Bulan dan tahun harus berupa angka valid!")
        jeda()
        return data
    total_semua, rekap = 0, []
    for i in range(len(data["paket"])):
        p = data["paket"].iloc[i]
        id_p, nama_p = str(p.get("id_paket", "")), str(p.get("nama_paket", ""))
        jumlah, pendapatan = 0, 0
        for j in range(len(data["reservasi"])):
            r = data["reservasi"].iloc[j]
            if str(r.get("status", "")).lower() == "selesai" and str(r.get("id_paket", "")) == id_p:
                parts = str(r.get("tanggal_keluar", "")).split("-")
                if len(parts) >= 2:
                    try:
                        if int(parts[0]) == tahun and int(parts[1]) == bulan:
                            jumlah += 1
                            pendapatan += int(float(r.get("total_biaya", 0)))
                    except:
                        pass
        if jumlah > 0:
            rekap.append({"id_paket": id_p, "nama_paket": nama_p, "jumlah": jumlah, "total": pendapatan})
            total_semua += pendapatan
    if len(rekap) == 0:
        print(f"\nTidak ada data penitipan selesai pada {tahun}-{bulan:02d}.")
    else:
        print(f"\nLAPORAN PENDAPATAN BULAN {bulan:02d}/{tahun}")
        garis(55)
        print(f"{'ID Paket':<10} {'Nama Paket':<15} {'Jumlah':>8} {'Pendapatan':>16}")
        garis(55)
        for r in rekap:
            print(f"{r['id_paket']:<10} {r['nama_paket']:<15} {r['jumlah']:>8} {format_rupiah(r['total']):>16}")
        garis(55)
        print(f"{'TOTAL KESELURUHAN':<35} {format_rupiah(total_semua):>16}")
        if input("\nSimpan laporan ke CSV? (y/n): ").strip().lower() == "y":
            nama_file = f"laporan_pendapatan_{tahun}_{bulan:02d}.csv"
            pd.DataFrame(rekap).to_csv(nama_file, index=False)
            print("Laporan berhasil disimpan ke", nama_file)
    jeda()
    return data

def riwayat_admin(data):
    bersihkan_layar()
    print("=== RIWAYAT PENITIPAN ===")
    selesai = []
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        if str(r.get("status", "")).lower() == "selesai": selesai.append(r)
    if len(selesai) == 0:
        print("Belum ada riwayat penitipan.")
    else:
        tampilkan_reservasi(pd.DataFrame(selesai))
    jeda()

def daftar_pengguna(data):
    bersihkan_layar()
    print("=== DAFTAR PENGGUNA ===\n")
    tampilkan_users(data["users"])
    if input("\nUbah data pengguna? (y/n): ").strip().lower() == "y":
        id_user = input("Masukkan ID Pengguna: ").strip()
        idx = cari_indeks(data["users"], "id_users", id_user)
        if idx == -1:
            print("ID pengguna tidak ditemukan!")
        else:
            nama, nomor, password = input("Nama baru    : ").strip(), input("Nomor HP baru: ").strip(), input("Password baru: ").strip()
            if not (nama and nomor and password):
                print("Data wajib diisi!")
            else:
                data["users"].at[idx, "nama"] = nama
                data["users"].at[idx, "nomor_hp"] = str(nomor)
                data["users"].at[idx, "password"] = password
                simpan(data, "users")
                print("Data pengguna berhasil diubah!")
        jeda()
    return data

def kelola_paket(data):
    while True:
        bersihkan_layar()
        print("=== KELOLA PAKET PENITIPAN ===\n1. Lihat Paket\n2. Tambah Paket\n3. Ubah Paket\n4. Hapus Paket\n0. Kembali")
        pilih = input("Pilih menu: ").strip()
        if pilih == "1":
            bersihkan_layar()
            print("=== DAFTAR PAKET PENITIPAN ===\n")
            tampilkan_paket(data["paket"])
            jeda()
        elif pilih == "2":
            bersihkan_layar()
            print("=== TAMBAH PAKET PENITIPAN ===")
            nama, tarif, fasilitas = input("Nama Paket : ").strip(), input("Tarif/Hari : ").strip(), input("Fasilitas  : ").strip()
            try:
                tarif_int = int(tarif)
                if not nama or not fasilitas or tarif_int < 0:
                    print("Data tidak boleh kosong dan tarif harus positif!")
                else:
                    id_baru = buat_id("P", data["paket"], "id_paket")
                    baru = {"id_paket": id_baru, "nama_paket": nama, "tarif_per_hari": tarif_int, "fasilitas": fasilitas}
                    data["paket"] = pd.concat([data["paket"], pd.DataFrame([baru])], ignore_index=True)
                    simpan(data, "paket")
                    print(f"Paket berhasil ditambahkan! ID: {id_baru}")
            except:
                print("Tarif harus berupa angka!")
            jeda()
        elif pilih == "3":
            bersihkan_layar()
            print("=== UBAH PAKET PENITIPAN ===\n")
            tampilkan_paket(data["paket"])
            idp = input("\nMasukkan ID Paket: ").strip()
            idx = cari_indeks(data["paket"], "id_paket", idp)
            if idx == -1:
                print("ID paket tidak ditemukan!")
            else:
                print(f"Data saat ini: {data['paket'].iloc[idx]['nama_paket']} - {format_rupiah(data['paket'].iloc[idx]['tarif_per_hari'])}")
                nama, tarif, fasilitas = input("Nama baru     : ").strip(), input("Tarif/Hari baru: ").strip(), input("Fasilitas baru: ").strip()
                try:
                    tarif_int = int(tarif)
                    if not nama or not fasilitas or tarif_int < 0:
                        print("Data tidak boleh kosong!")
                    else:
                        data["paket"].at[idx, "nama_paket"] = nama
                        data["paket"].at[idx, "tarif_per_hari"] = tarif_int
                        data["paket"].at[idx, "fasilitas"] = fasilitas
                        simpan(data, "paket")
                        print("Data paket berhasil diubah!")
                except:
                    print("Tarif harus berupa angka!")
            jeda()
        elif pilih == "4":
            bersihkan_layar()
            print("=== HAPUS PAKET PENITIPAN ===\n")
            tampilkan_paket(data["paket"])
            idp = input("\nMasukkan ID Paket: ").strip()
            idx = cari_indeks(data["paket"], "id_paket", idp)
            if idx == -1:
                print("ID paket tidak ditemukan!")
            elif input("Yakin hapus? (y/n): ").lower() == "y":
                data["paket"] = data["paket"].drop(idx).reset_index(drop=True)
                simpan(data, "paket")
                print("Paket berhasil dihapus!")
            else:
                print("Dibatalkan.")
            jeda()
        elif pilih == "0": break
        else: print("Pilihan tidak tersedia!"); jeda()
    return data

def menu_admin(data):
    while True:
        bersihkan_layar()
        print("=" * 35 + "\n           MENU ADMIN\n" + "=" * 35 + "\n1. Monitoring Hewan Dititipkan\n2. Kelola Kandang (Master Kandang)\n3. Monitoring Reservasi\n4. Laporan Pendapatan\n5. Riwayat Penitipan\n6. Daftar Pengguna\n7. Kelola Paket Penitipan\n8. Tambah Akun Petugas\n0. Logout")
        pilih = input("Pilih menu: ").strip()
        if pilih == "1": monitoring_hewan(data)
        elif pilih == "2": data = kelola_kandang(data)
        elif pilih == "3": monitoring_reservasi(data)
        elif pilih == "4": data = laporan_pendapatan(data)
        elif pilih == "5": riwayat_admin(data)
        elif pilih == "6": data = daftar_pengguna(data)
        elif pilih == "7": data = kelola_paket(data)
        elif pilih == "8": data = tambah_akun_petugas(data)
        elif pilih == "0": print("Logout berhasil!"); break
        else: print("Pilihan tidak tersedia!"); jeda()

def kelola_hewan(data):
    while True:
        bersihkan_layar()
        print("=== KELOLA DATA HEWAN ===\n1. Lihat Data Hewan\n2. Tambah Data Hewan (Walk-in)\n3. Ubah Data Hewan (Koreksi Ukuran/Catatan)\n0. Kembali")
        pilih = input("Pilih menu: ").strip()
        if pilih == "1":
            bersihkan_layar()
            print("=== DAFTAR HEWAN ===\n")
            tampilkan_hewan(data["hewan"])
            jeda()
        elif pilih == "2":
            bersihkan_layar()
            print("=== TAMBAH DATA HEWAN (TAMU WALK-IN) ===")
            id_cust = input("Masukkan ID Pemilik: ").strip()
            if cari_indeks(data["users"], "id_users", id_cust) == -1:
                print("ID Pemilik tidak ditemukan!")
            else:
                nama, jenis = input("Nama Hewan : ").strip(), input("Jenis Hewan: ").strip()
                ukuran, catatan = input("Ukuran (Kecil/Sedang/Besar): ").strip(), input("Catatan    : ").strip()
                if not (nama and jenis and ukuran):
                    print("Nama, jenis, dan ukuran wajib diisi!")
                else:
                    id_baru = buat_id("H", data["hewan"], "id_hewan")
                    baru = {"id_hewan": id_baru, "id_pemilik": id_cust, "nama": nama, "jenis": jenis, "ukuran": ukuran, "catatan": catatan}
                    data["hewan"] = pd.concat([data["hewan"], pd.DataFrame([baru])], ignore_index=True)
                    simpan(data, "hewan")
                    print(f"Data hewan berhasil ditambahkan! ID: {id_baru}")
            jeda()
        elif pilih == "3":
            bersihkan_layar()
            print("=== UBAH DATA HEWAN ===\n")
            tampilkan_hewan(data["hewan"])
            idh = input("\nMasukkan ID Hewan: ").strip()
            idx = cari_indeks(data["hewan"], "id_hewan", idh)
            if idx == -1:
                print("ID hewan tidak ditemukan!")
            else:
                h_lama = data["hewan"].iloc[idx]
                print(f"\nData saat ini: {h_lama.get('nama')} | Jenis: {h_lama.get('jenis')} | Ukuran: {h_lama.get('ukuran')}")
                nama = input(f"Nama baru [{h_lama.get('nama')}]: ").strip() or str(h_lama.get('nama'))
                jenis = input(f"Jenis baru [{h_lama.get('jenis')}]: ").strip() or str(h_lama.get('jenis'))
                ukuran = input(f"Ukuran baru (Kecil/Sedang/Besar) [{h_lama.get('ukuran')}]: ").strip() or str(h_lama.get('ukuran'))
                catatan = input(f"Catatan baru [{h_lama.get('catatan')}]: ").strip() or str(h_lama.get('catatan'))
                
                data["hewan"].at[idx, "nama"] = nama
                data["hewan"].at[idx, "jenis"] = jenis
                data["hewan"].at[idx, "ukuran"] = ukuran
                data["hewan"].at[idx, "catatan"] = catatan
                simpan(data, "hewan")
                print("Data hewan berhasil diubah!")
            jeda()
        elif pilih == "0": break
        else: print("Pilihan tidak tersedia!"); jeda()
    return data

def kelola_kandang(data):
    while True:
        bersihkan_layar()
        print("=== KELOLA KANDANG ===\n1. Lihat Kandang\n2. Tambah Kandang\n3. Ubah Kandang\n4. Hapus Kandang\n0. Kembali")
        pilih = input("Pilih menu: ").strip()
        if pilih == "1":
            monitoring_kandang(data, jeda_tampil=True)
        elif pilih == "2":
            bersihkan_layar()
            print("=== TAMBAH KANDANG ===")
            ukuran = input("Ukuran (Kecil/Sedang/Besar): ").strip()
            if not ukuran:
                print("Ukuran wajib diisi!")
            else:
                id_baru = buat_id("K", data["kandang"], "id_kandang")
                baru = {"id_kandang": id_baru, "kode": id_baru, "ukuran": ukuran, "status": "kosong"}
                data["kandang"] = pd.concat([data["kandang"], pd.DataFrame([baru])], ignore_index=True)
                simpan(data, "kandang")
                print(f"Kandang berhasil ditambahkan! ID: {id_baru}")
            jeda()
        elif pilih == "3":
            bersihkan_layar()
            print("=== UBAH KANDANG ===\n")
            tampilkan_kandang(data["kandang"])
            idk = input("\nMasukkan ID Kandang: ").strip()
            idx = cari_indeks(data["kandang"], "id_kandang", idk)
            if idx == -1:
                print("ID kandang tidak ditemukan!")
            else:
                ukuran, status = input("Ukuran baru : ").strip(), input("Status baru (kosong/terisi): ").strip().lower()
                if not ukuran or status not in ["kosong", "terisi"]:
                    print("Data tidak valid!")
                else:
                    data["kandang"].at[idx, "ukuran"] = ukuran
                    data["kandang"].at[idx, "status"] = status
                    simpan(data, "kandang")
                    print("Kandang berhasil diubah!")
            jeda()
        elif pilih == "4":
            bersihkan_layar()
            print("=== HAPUS KANDANG ===\n")
            tampilkan_kandang(data["kandang"])
            idk = input("\nMasukkan ID Kandang: ").strip()
            idx = cari_indeks(data["kandang"], "id_kandang", idk)
            if idx == -1:
                print("ID kandang tidak ditemukan!")
            else:
                masih_dipakai = False
                for j in range(len(data["reservasi"])):
                    r = data["reservasi"].iloc[j]
                    if str(r.get("id_kandang", "")) == idk and str(r.get("status", "")).lower() in ["menunggu", "disetujui", "check-in"]:
                        masih_dipakai = True
                        break
                if masih_dipakai:
                    print("Kandang masih dipakai reservasi aktif, tidak bisa dihapus!")
                elif input("Yakin hapus? (y/n): ").lower() == "y":
                    data["kandang"] = data["kandang"].drop(idx).reset_index(drop=True)
                    simpan(data, "kandang")
                    print("Kandang berhasil dihapus!")
                else:
                    print("Dibatalkan.")
            jeda()
        elif pilih == "0": break
        else: print("Pilihan tidak tersedia!"); jeda()
    return data

def verifikasi_reservasi(data):
    bersihkan_layar()
    print("=== VERIFIKASI RESERVASI ===")
    tunggu = []
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        if str(r.get("status", "")).lower() == "menunggu": tunggu.append(r)
    if len(tunggu) == 0:
        print("Tidak ada reservasi menunggu verifikasi.")
    else:
        tampilkan_reservasi(pd.DataFrame(tunggu))
        idr = input("\nMasukkan ID Reservasi: ").strip()
        idx = cari_indeks(data["reservasi"], "id_reservasi", idr)
        if idx == -1:
            print("ID reservasi tidak ditemukan!")
        else:
            pilih = input("\n1. Setujui\n2. Tolak\nPilih: ").strip()
            if pilih == "1":
                data["reservasi"].at[idx, "status"] = "disetujui"
                simpan(data, "reservasi")
                print("Reservasi disetujui.")
            elif pilih == "2":
                data["reservasi"].at[idx, "status"] = "ditolak"
                simpan(data, "reservasi")
                print("Reservasi ditolak.")
            else:
                print("Pilihan tidak tersedia!")
    jeda()
    return data

def rekap_paket_reservasi(data):
    bersihkan_layar()
    print("=== MONITORING PAKET & REKAP RESERVASI ===")
    if len(data["paket"]) == 0:
        print("Belum ada data paket penitipan.")
        jeda()
        return
    header = f"{'ID':<6} {'Nama Paket':<15} {'Tarif/Hari':>12}  {'Aktif':>7} {'Menunggu':>9} {'Disetujui':>10} {'Selesai':>8} {'Total':>7}"
    print(header)
    garis(len(header))
    for i in range(len(data["paket"])):
        p = data["paket"].iloc[i]
        id_p = str(p.get("id_paket", "")).strip()
        aktif, menunggu, disetujui, selesai = 0, 0, 0, 0
        for j in range(len(data["reservasi"])):
            r = data["reservasi"].iloc[j]
            if str(r.get("id_paket", "")).strip() == id_p:
                st = str(r.get("status", "")).strip().lower()
                if st == "check-in": aktif += 1
                elif st == "menunggu": menunggu += 1
                elif st == "disetujui": disetujui += 1
                elif st == "selesai": selesai += 1
        total = aktif + menunggu + disetujui + selesai
        tarif = format_rupiah(p.get("tarif_per_hari", 0))
        print(f"{id_p:<6} {str(p.get('nama_paket','')):<15} {tarif:>12}  {aktif:>7} {menunggu:>9} {disetujui:>10} {selesai:>8} {total:>7}")
    garis(len(header))
    print("\nFasilitas Paket:")
    for i in range(len(data["paket"])):
        p = data["paket"].iloc[i]
        print(f"- {p.get('nama_paket', '')} ({p.get('id_paket', '')}): {p.get('fasilitas', '-')}")
    jeda()

def layanan_checkin_checkout(data):
    while True:
        bersihkan_layar()
        print("=" * 70)
        print("                 LAYANAN CHECK-IN & CHECK-OUT")
        print("=" * 70)
        
        aktif = []
        for i in range(len(data["reservasi"])):
            r = data["reservasi"].iloc[i]
            st = str(r.get("status", "")).strip().lower()
            if st in ["disetujui", "check-in"]:
                aktif.append(r)
        
        if len(aktif) == 0:
            print("\nTidak ada reservasi yang siap Check-in atau sedang Check-in.\n")
        else:
            print(f"\nDAFTAR RESERVASI AKTIF ({len(aktif)} Data):")
            header = f"{'ID':<6} {'Pemilik':<15} {'Hewan':<12} {'Paket':<10} {'Kandang':<8} {'Masuk':<11} {'Keluar':<11} {'Status':<10}"
            print(header)
            garis(len(header))
            for r in aktif:
                id_r = str(r.get("id_reservasi", ""))
                id_h = str(r.get("id_hewan", ""))
                nama_h = "-"
                pemilik_h = "-"
                idx_h = cari_indeks(data["hewan"], "id_hewan", id_h)
                if idx_h != -1:
                    h = data["hewan"].iloc[idx_h]
                    nama_h = str(h.get("nama", "-"))
                    idx_u = cari_indeks(data["users"], "id_users", str(h.get("id_pemilik", "-")))
                    if idx_u != -1:
                        pemilik_h = str(data["users"].iloc[idx_u].get("nama", "-"))
                
                id_p = str(r.get("id_paket", ""))
                nama_p = id_p
                idx_p = cari_indeks(data["paket"], "id_paket", id_p)
                if idx_p != -1:
                    nama_p = str(data["paket"].iloc[idx_p].get("nama_paket", id_p))
                
                kandang = str(r.get("id_kandang", "-"))
                masuk = str(r.get("tanggal_masuk", ""))
                keluar = str(r.get("tanggal_keluar", ""))
                status = str(r.get("status", "")).capitalize()
                
                print(f"{id_r:<6} {pemilik_h[:14]:<15} {nama_h[:11]:<12} {nama_p[:9]:<10} {kandang:<8} {masuk:<11} {keluar:<11} {status:<10}")
            garis(len(header))
            
        print("\nPilihan Aksi:")
        print("1. Proses Check-in (Khusus status 'Disetujui')")
        print("2. Proses Check-out (Khusus status 'Check-in')")
        print("0. Kembali ke Menu Petugas")
        pilih = input("\nPilih menu: ").strip()
        
        if pilih == "1":
            idr = input("\nMasukkan ID Reservasi yang akan Check-in (0 untuk batal): ").strip()
            if idr == "0" or not idr:
                continue
            idx = cari_indeks(data["reservasi"], "id_reservasi", idr)
            if idx == -1:
                print("ID reservasi tidak ditemukan!")
                jeda()
                continue
            r = data["reservasi"].iloc[idx]
            if str(r.get("status", "")).lower() != "disetujui":
                print(f"Status reservasi ini adalah '{r.get('status')}', bukan 'disetujui'!")
                jeda()
                continue
            
            idk = str(r.get("id_kandang", "-")).strip()
            if idk in ["-", "", "nan"]:
                ukuran = "kecil"
                idx_h = cari_indeks(data["hewan"], "id_hewan", str(r["id_hewan"]))
                if idx_h != -1:
                    ukuran = str(data["hewan"].iloc[idx_h].get("ukuran", "kecil"))
                tersedia = kandang_tersedia(data, ukuran, str(r["tanggal_masuk"]), str(r["tanggal_keluar"]))
                if len(tersedia) == 0:
                    print("Tidak ada kandang tersedia!")
                    jeda()
                    continue
                print("\nKandang tersedia:")
                tampilkan_kandang(tersedia)
                idk = input("Pilih ID Kandang: ").strip()
                if cari_indeks(tersedia, "id_kandang", idk) == -1:
                    print("ID kandang tidak valid!")
                    jeda()
                    continue
                data["reservasi"].at[idx, "id_kandang"] = idk
            
            idx_k = cari_indeks(data["kandang"], "id_kandang", idk)
            if idx_k != -1:
                data["kandang"].at[idx_k, "status"] = "terisi"
                simpan(data, "kandang")
            data["reservasi"].at[idx, "status"] = "check-in"
            simpan(data, "reservasi")
            print(f"\nCheck-in berhasil! Hewan menempati kandang: {idk}")
            jeda()
            
        elif pilih == "2":
            idr = input("\nMasukkan ID Reservasi yang akan Check-out (0 untuk batal): ").strip()
            if idr == "0" or not idr:
                continue
            idx = cari_indeks(data["reservasi"], "id_reservasi", idr)
            if idx == -1:
                print("ID reservasi tidak ditemukan!")
                jeda()
                continue
            r = data["reservasi"].iloc[idx]
            if str(r.get("status", "")).lower() != "check-in":
                print(f"Status reservasi ini adalah '{r.get('status')}', tidak sedang check-in!")
                jeda()
                continue
            
            tgl_ambil = input("Tanggal pengambilan (YYYY-MM-DD): ").strip()
            if not cek_format_tanggal(tgl_ambil):
                print("Format tanggal tidak valid! Gunakan format YYYY-MM-DD.")
                jeda()
                continue
            
            tgl_keluar = str(r["tanggal_keluar"]).strip()
            biaya_awal = int(float(r.get("total_biaya", 0)))
            tarif = 0
            idx_p = cari_indeks(data["paket"], "id_paket", str(r["id_paket"]))
            if idx_p != -1:
                tarif = int(data["paket"].iloc[idx_p]["tarif_per_hari"])
            selisih = hitung_selisih_hari(tgl_keluar, tgl_ambil)
            telat = selisih if selisih > 0 else 0
            denda = tarif * telat
            total_akhir = biaya_awal + denda
            
            print("\n--- Rincian Check-out ---")
            print(f"Biaya awal     : {format_rupiah(biaya_awal)}")
            print(f"Keterlambatan  : {telat} hari")
            print(f"Denda          : {format_rupiah(denda)}")
            print(f"Total akhir    : {format_rupiah(total_akhir)}")
            
            if input("\nKonfirmasi check-out? (y/n): ").lower() == "y":
                idk = str(r.get("id_kandang", "-"))
                data["reservasi"].at[idx, "status"] = "selesai"
                data["reservasi"].at[idx, "total_biaya"] = str(total_akhir)
                simpan(data, "reservasi")
                
                masih_ada_aktif = False
                for k in range(len(data["reservasi"])):
                    cek_r = data["reservasi"].iloc[k]
                    if str(cek_r["id_kandang"]) == idk and str(cek_r.get("status", "")).lower() == "check-in":
                        masih_ada_aktif = True
                        break
                if not masih_ada_aktif:
                    idx_k = cari_indeks(data["kandang"], "id_kandang", idk)
                    if idx_k != -1:
                        data["kandang"].at[idx_k, "status"] = "kosong"
                        simpan(data, "kandang")
                print("\nCheck-out berhasil! Kandang kembali kosong.")
            else:
                print("Check-out dibatalkan.")
            jeda()
            
        elif pilih == "0":
            break
        else:
            print("Pilihan tidak tersedia!")
            jeda()
            
    return data

def check_in(data):
    return layanan_checkin_checkout(data)

def check_out(data):
    return layanan_checkin_checkout(data)

def konfirmasi_pembayaran(data):
    bersihkan_layar()
    print("=== KONFIRMASI PEMBAYARAN ===")
    belum = []
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        if str(r.get("status_pembayaran", "")).lower() == "belum dibayar": belum.append(r)
    if len(belum) == 0:
        print("Tidak ada pembayaran yang perlu dikonfirmasi.")
    else:
        tampilkan_reservasi(pd.DataFrame(belum))
        idr = input("\nMasukkan ID Reservasi: ").strip()
        idx = cari_indeks(data["reservasi"], "id_reservasi", idr)
        if idx == -1:
            print("ID reservasi tidak ditemukan!")
        elif input("Konfirmasi pembayaran lunas? (y/n): ").lower() == "y":
            data["reservasi"].at[idx, "status_pembayaran"] = "lunas"
            simpan(data, "reservasi")
            print("\nPembayaran dikonfirmasi lunas!")
        else:
            print("\nDibatalkan.")
    jeda()
    return data

def cari_data_customer(data):
    bersihkan_layar()
    print("=== CARI DATA CUSTOMER ===")
    kunci = input("Masukkan ID / Nama / Username: ").strip().lower()
    ditemukan = []
    for i in range(len(data["users"])):
        u = data["users"].iloc[i]
        if str(u.get("role", "")).lower() == "customer":
            if kunci in str(u.get("id_users", "")).lower() or kunci in str(u.get("nama", "")).lower() or kunci in str(u.get("username", "")).lower():
                ditemukan.append(u)
    if len(ditemukan) == 0:
        print("\nData customer tidak ditemukan!")
    else:
        df_hasil = pd.DataFrame(ditemukan)
        print("\nData Customer:")
        tampilkan_users(df_hasil)
        id_cust = str(df_hasil.iloc[0]["id_users"])
        hewan_list = []
        for j in range(len(data["hewan"])):
            h = data["hewan"].iloc[j]
            if str(h.get("id_pemilik", "")) == id_cust: hewan_list.append(h)
        print("\nData Hewan Customer:")
        tampilkan_hewan(pd.DataFrame(hewan_list))
    jeda()
    return data

def menu_petugas(data, user):
    while True:
        bersihkan_layar()
        print("=" * 35 + "\n          MENU PETUGAS\n" + "=" * 35 + "\n1. Layanan Check-in & Check-out\n2. Verifikasi Reservasi\n3. Monitoring Kandang\n4. Lihat Paket & Rekap Reservasi\n5. Kelola Data Hewan\n6. Konfirmasi Pembayaran\n7. Cari Data Customer\n8. Ubah Password\n0. Logout")
        pilih = input("Pilih menu: ").strip()
        if pilih == "1": data = layanan_checkin_checkout(data)
        elif pilih == "2": data = verifikasi_reservasi(data)
        elif pilih == "3": monitoring_kandang(data)
        elif pilih == "4": rekap_paket_reservasi(data)
        elif pilih == "5": data = kelola_hewan(data)
        elif pilih == "6": data = konfirmasi_pembayaran(data)
        elif pilih == "7": data = cari_data_customer(data)
        elif pilih == "8": data, user = ubah_password(data, user)
        elif pilih == "0": print("Logout berhasil!"); break
        else: print("Pilihan tidak tersedia!"); jeda()
    return data

def tambah_hewan(data, id_login):
    bersihkan_layar()
    print("=== TAMBAH DATA HEWAN ===")
    nama, jenis = input("Nama Hewan : ").strip(), input("Jenis Hewan: ").strip()
    ukuran, catatan = input("Ukuran (Kecil/Sedang/Besar): ").strip(), input("Catatan    : ").strip()
    if not (nama and jenis and ukuran):
        print("\nNama, jenis, dan ukuran wajib diisi!")
    else:
        id_baru = buat_id("H", data["hewan"], "id_hewan")
        baru = {"id_hewan": id_baru, "id_pemilik": id_login, "nama": nama, "jenis": jenis, "ukuran": ukuran, "catatan": catatan}
        data["hewan"] = pd.concat([data["hewan"], pd.DataFrame([baru])], ignore_index=True)
        simpan(data, "hewan")
        print(f"\nData hewan berhasil ditambahkan! ID Hewan: {id_baru}")
    jeda()
    return data

def lihat_hewan(data, id_login):
    bersihkan_layar()
    print("=== DAFTAR HEWAN SAYA ===")
    milik = []
    for i in range(len(data["hewan"])):
        h = data["hewan"].iloc[i]
        if str(h.get("id_pemilik", "")) == str(id_login): milik.append(h)
    if len(milik) == 0:
        print("Anda belum memiliki data hewan.")
    else:
        tampilkan_hewan(pd.DataFrame(milik))
    jeda()

def lihat_paket(data):
    bersihkan_layar()
    print("=== DAFTAR PAKET PENITIPAN ===")
    tampilkan_paket(data["paket"])
    jeda()

def buat_reservasi(data, id_login):
    bersihkan_layar()
    print("=== RESERVASI PENITIPAN ===")
    milik = []
    for i in range(len(data["hewan"])):
        h = data["hewan"].iloc[i]
        if str(h.get("id_pemilik", "")) == str(id_login): milik.append(h)
    if len(milik) == 0:
        print("Anda belum punya data hewan. Tambahkan hewan terlebih dahulu (Menu 1).")
        jeda()
        return data
    if len(data["paket"]) == 0:
        print("Belum ada paket tersedia.")
        jeda()
        return data
    print("\nHewan Anda:")
    tampilkan_hewan(pd.DataFrame(milik))
    idh = input("\nMasukkan ID Hewan: ").strip()
    idx_h = -1
    for i in range(len(milik)):
        if str(milik[i]["id_hewan"]) == idh:
            idx_h = i
            break
    if idx_h == -1:
        print("ID hewan tidak ditemukan!")
        jeda()
        return data
    hewan_pilih = milik[idx_h]
    print("\nPaket Tersedia:")
    for i in range(len(data["paket"])):
        p = data["paket"].iloc[i]
        print(f"{i + 1}. {p['nama_paket']} - {format_rupiah(p['tarif_per_hari'])}/hari ({p.get('fasilitas','')})")
    try:
        no = int(input("\nPilih paket (nomor): ").strip())
        if no < 1 or no > len(data["paket"]):
            print("Pilihan paket tidak valid!")
            jeda()
            return data
    except:
        print("Input harus berupa angka!")
        jeda()
        return data
    p = data["paket"].iloc[no - 1]
    tgl_masuk = input("Tanggal masuk  (YYYY-MM-DD): ").strip()
    tgl_keluar = input("Tanggal keluar (YYYY-MM-DD): ").strip()
    if not (cek_format_tanggal(tgl_masuk) and cek_format_tanggal(tgl_keluar)):
        print("Format tanggal salah! Gunakan format YYYY-MM-DD.")
        jeda()
        return data
    lama = hitung_selisih_hari(tgl_masuk, tgl_keluar)
    if lama <= 0:
        print("Tanggal keluar harus setelah tanggal masuk!")
        jeda()
        return data
    tersedia = kandang_tersedia(data, hewan_pilih["ukuran"], tgl_masuk, tgl_keluar)
    if len(tersedia) == 0:
        print("\nTidak ada kandang yang tersedia pada rentang tanggal tersebut!")
        print("Silakan pilih tanggal lain atau hubungi petugas.")
        jeda()
        return data
    print(f"\nPilihan Kandang Tersedia (Rekomendasi Ukuran: {hewan_pilih['ukuran']}):")
    tampilkan_kandang(tersedia)
    pilih_k = input("\nPilih ID Kandang (Tekan Enter untuk pilih otomatis): ").strip()
    if not pilih_k:
        id_kandang = str(tersedia.iloc[0]["id_kandang"])
    else:
        idx_pilih = cari_indeks(tersedia, "id_kandang", pilih_k)
        if idx_pilih != -1:
            id_kandang = str(tersedia.iloc[idx_pilih]["id_kandang"])
        else:
            print("ID kandang yang dipilih tidak ada dalam daftar tersedia! Memilih kandang otomatis...")
            id_kandang = str(tersedia.iloc[0]["id_kandang"])
    tarif = int(p["tarif_per_hari"])
    total = tarif * lama
    print("\n=== DETAIL RESERVASI ===")
    print(f"Nama Hewan : {hewan_pilih['nama']}")
    print(f"Paket      : {p['nama_paket']}")
    print(f"Kandang    : {id_kandang}")
    print(f"Lama Titip : {lama} hari")
    print(f"Tarif/Hari : {format_rupiah(tarif)}")
    print(f"Total Biaya: {format_rupiah(total)}")
    if input("\nSimpan reservasi? (y/n): ").lower() == "y":
        idr = buat_id("R", data["reservasi"], "id_reservasi")
        baru = {"id_reservasi": idr, "id_hewan": hewan_pilih["id_hewan"], "id_paket": p["id_paket"], "id_kandang": id_kandang,
                "tanggal_masuk": tgl_masuk, "tanggal_keluar": tgl_keluar, "status": "menunggu", "total_biaya": total, "status_pembayaran": "belum dibayar"}
        data["reservasi"] = pd.concat([data["reservasi"], pd.DataFrame([baru])], ignore_index=True)
        simpan(data, "reservasi")
        print(f"\nReservasi berhasil disimpan! ID: {idr}")
        print(f"Kandang dialokasikan: {id_kandang} (Menunggu verifikasi petugas)")
    else:
        print("Reservasi dibatalkan.")
    jeda()
    return data


def batalkan_reservasi(data, id_login):
    bersihkan_layar()
    print("=== BATALKAN RESERVASI ===")

    milik_hewan = []

    for i in range(len(data["hewan"])):
        h = data["hewan"].iloc[i]

        if str(h["id_pemilik"]) == str(id_login):
            milik_hewan.append(str(h["id_hewan"]))

    bisa_batal = []

    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]

        if (str(r.get("id_hewan", "")) in milik_hewan
                and str(r.get("status", "")).lower() == "menunggu"):
            bisa_batal.append(r)

    if len(bisa_batal) == 0:
        print("Tidak ada reservasi yang dapat dibatalkan.")

    else:
        print("\nDaftar reservasi yang dapat dibatalkan:")
        tampilkan_reservasi(pd.DataFrame(bisa_batal))

        idr = input(
            "\nMasukkan ID Reservasi yang ingin dibatalkan: "
        ).strip()

        idx = cari_indeks(
            data["reservasi"], "id_reservasi", idr
        )

        id_bisa_batal = []

        for i in range(len(bisa_batal)):
            id_bisa_batal.append(
                str(bisa_batal[i]["id_reservasi"])
            )

        if idr not in id_bisa_batal or idx == -1:
            print("Reservasi tidak ditemukan atau tidak dapat dibatalkan!")

        elif input("Yakin ingin membatalkan reservasi ini? (y/n): ").lower() == "y":
            data["reservasi"].at[idx, "status"] = "dibatalkan"

            simpan(data, "reservasi")

            print("\nReservasi berhasil dibatalkan.")

        else:
            print("\nPembatalan dibatalkan.")

    jeda()
    return data


def riwayat_penitipan(data, id_login):
    bersihkan_layar()
    print("=== RIWAYAT PENITIPAN ===")
    milik_hewan = []
    for i in range(len(data["hewan"])):
        if str(data["hewan"].iloc[i]["id_pemilik"]) == str(id_login):
            milik_hewan.append(str(data["hewan"].iloc[i]["id_hewan"]))
    riwayat = []
    for i in range(len(data["reservasi"])):
        r = data["reservasi"].iloc[i]
        if str(r.get("id_hewan", "")) in milik_hewan: riwayat.append(r)
    if len(riwayat) == 0:
        print("Belum ada riwayat penitipan.")
    else:
        tampilkan_reservasi(pd.DataFrame(riwayat))
    jeda()


def menu_reservasi(data, id_login):
    while True:
        bersihkan_layar()
        print("=== MENU RESERVASI ===")
        print("1. Reservasi yang Sudah Dibuat")
        print("2. Buat Reservasi Baru")
        print("0. Kembali")

        pilih = input("Pilih menu: ").strip()

        if pilih == "1":
            bersihkan_layar()
            print("=== RESERVASI YANG SUDAH DIBUAT ===")

            milik_hewan = []

            for i in range(len(data["hewan"])):
                h = data["hewan"].iloc[i]

                if str(h["id_pemilik"]) == str(id_login):
                    milik_hewan.append(str(h["id_hewan"]))

            reservasi_saya = []

            for i in range(len(data["reservasi"])):
                r = data["reservasi"].iloc[i]

                if str(r.get("id_hewan", "")) in milik_hewan:
                    reservasi_saya.append(r)

            if len(reservasi_saya) == 0:
                print("Anda belum memiliki reservasi.")
                jeda()

            else:
                tampilkan_reservasi(pd.DataFrame(reservasi_saya))

                print("\n1. Batalkan Reservasi")
                print("0. Kembali")

                aksi = input("Pilih menu: ").strip()

                if aksi == "1":
                    data = batalkan_reservasi(data, id_login)

                elif aksi == "0":
                    continue

                else:
                    print("Pilihan tidak tersedia!")
                    jeda()

        elif pilih == "2":
            data = buat_reservasi(data, id_login)

        elif pilih == "0":
            break

        else:
            print("Pilihan tidak tersedia!")
            jeda()

    return data



def menu_customer(data, user):
    id_login = user["id_users"]

    while True:
        bersihkan_layar()
        print("=" * 35)
        print("          MENU CUSTOMER")
        print("=" * 35)
        print("1. Tambah Data Hewan")
        print("2. Lihat Data Hewan")
        print("3. Lihat Paket Penitipan")
        print("4. Reservasi")
        print("5. Riwayat Penitipan")
        print("6. Profil Pengguna")
        print("0. Logout")

        pilih = input("Pilih menu: ").strip()

        if pilih == "1":
            data = tambah_hewan(data, id_login)
        elif pilih == "2":
            lihat_hewan(data, id_login)
        elif pilih == "3":
            lihat_paket(data)
        elif pilih == "4":
            data = menu_reservasi(data, id_login)
        elif pilih == "5":
            riwayat_penitipan(data, id_login)
        elif pilih == "6":
            data, user = profil(data, user)
        elif pilih == "0":
            print("Logout berhasil!")
            break
        else:
            print("Pilihan tidak tersedia!")
            jeda()

    return data


def main():
    os.chdir(os.path.dirname(os.path.abspath(__file__)))
    data = muat_data()

    while True:
        bersihkan_layar()
        print("=" * 35)
        print("       Selamat Datang!")
        print("       SIPAWS PET HOTEL")
        print("=" * 35)
        print("1. Login")
        print("2. Registrasi")
        print("0. Keluar")

        pilih = input("Pilih menu: ").strip()

        if pilih == "1":
            user = login(data)

            if user:
                role = str(user.get("role", "")).lower()

                if role == "admin":
                    menu_admin(data)
                elif role == "petugas":
                    data = menu_petugas(data, user)
                elif role == "customer":
                    data = menu_customer(data, user)
                else:
                    print("Role pengguna tidak dikenali!")
                    jeda()

        elif pilih == "2":
            data = registrasi(data)

        elif pilih == "0":
            bersihkan_layar()
            print("Terima kasih telah menggunakan SIPAWS!")
            break

        else:
            print("Pilihan tidak tersedia!")
            jeda()


if __name__ == "__main__":
    main()
