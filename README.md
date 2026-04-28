# JCDSBSDAM-31_Alpha
# Marketing Analytics: Hotel Cancelation Prediction Using Machine Learning to Optimize Hotel Overbooking Timing
Luthfia Rahmirarti
Faishal Hananta Aji

# Stakeholder
Bidang sales dan marketing hotel

# Permasalahan
- Bagaimana cara memprediksi apakah seorang calon customer yang ingin melakukan reservasi kamar nantinya akan membatalkan reservasi kamar tersebut dari dini hari, untuk menghindari kasus dimana terdapat dua atau lebih pemesanan/reservasi kamar yang bertabrakan.
- Bagaimana melihat faktor-faktor yang paling mempengaruhi kemungkinan seorang customer untuk membatalkan reservasi kamar.

# Tujuan
- Menemukan sistem yang dapat berperan sebagai alternatif/pembantu terhadap strategi overbooking hotel dalam menangani pembatalan registrasi kamar hotel, terutama untuk menghindari kasus kesalahan overbooking dimana terdapat dua atau lebih pemesanan/reservasi kamar yang bertabrakan.
- Melihat faktor-faktor yang paling mempengaruhi kemungkinan seorang customer untuk membatalkan reservasi kamar.

# Insight Kunci
1. Model yang bisa memprediksi pembatalan registrasi kamar hotel dengan baik: model Random Forest
   
2. Kemungkinan registrasi kamar dibatalkan akan lebih tinggi jika:
    - Customer melakukan pembayaran deposit yang non-refundable
    - Customer sering melakukan pembatalan registrasi kamar sebelumnya
    - Jumlah permintaan khusus yang dibuat saat memesan kamar sedikit
    - Tipe customer Transient

3. Kemungkinan registrasi kamar dibatalkan akan lebih kecil jika:
    - Customer tidak melakukan pembayaran deposit yang non-refundable
    - Customer belum pernah melakukan pembatalan registrasi kamar sebelumnya
    - Jumlah permintaan khusus yang dibuat saat memesan kamar banyak
    - Customer mengindikasikan kalau ia membutuhkan jumlah parkir yang banyak
    - Tipe customer Transient-Party, atau bukan Transient
      
# Tools & Teknologi
- Python: pandas, numpy, seaborn, matplotlib, sklearn, category_encoders, imblearn, shap
- Visual Studio Code: sebagai alat dan media untuk proses analisis

# Dataset
Hotel Booking Demand
Keduanya dapat diakses di [https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand/dat
](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand/dat)
