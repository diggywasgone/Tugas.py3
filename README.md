# ==========================================
# PROGRAM ESTIMASI BIAYA BBM PERJALANAN
# ==========================================

def hitung_estimasi_bbm():
    print("--- Kalkulator Estimasi Biaya BBM ---")
    
    try:
        # Input dinamis dari pengguna
        # Sesuai gambar: Jarak = 180, Konsumsi = 40, Harga = 13000
        jarak = float(input("Masukkan jarak perjalanan (km): "))
        konsumsi_per_liter = float(input("Masukkan konsumsi BBM motor (km/liter): "))
        harga_per_liter = float(input("Masukkan harga bensin per liter (Rp): "))

        # 1. Menghitung total liter yang dibutuhkan
        total_liter = jarak / konsumsi_per_liter

        # 2. Menghitung total biaya
        total_biaya = total_liter * harga_per_liter

        # Menampilkan hasil
        print("\n" + "="*30)
        print(f"HASIL ESTIMASI:")
        print(f"Jarak Tempuh       : {jarak} km")
        print(f"BBM yang Dibutuhkan: {total_liter:.2f} liter")
        print(f"Total Biaya Bensin : Rp {total_biaya:,.0f}")
        print("="*30)

    except ValueError:
        print("Error: Mohon masukkan angka saja!")

# Menjalankan program
if __name__ == "__main__":
    hitung_estimasi_bbm()
    
