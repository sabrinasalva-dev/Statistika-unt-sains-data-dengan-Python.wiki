```

!pip install pandas numpy scipy matplotlib seaborn #untuk menginstal aket Python dari Python Package Index (PyPI) atau repositori lainnya. Dengan perintah ini, Anda dapat menambahkan fungsionalitas baru ke dalam proyek Python Anda.

```

**OUTPUT**

<img width="1017" alt="Screenshot 2024-10-12 at 1 21 00 AM" src="https://github.com/user-attachments/assets/f7503e25-1ae5-4500-b075-1673425ef256">


```

import pandas as pd  # Untuk manipulasi data
import numpy as np   # Untuk operasi numerik
from scipy import stats  # Untuk statistik
import matplotlib.pyplot as plt  # Untuk visualisasi data
import seaborn as sns  # Untuk visualisasi yang lebih menarik

```
```
data = pd.read_csv("/Users/mac/Documents/Eksplorasi mandiri/MentalHealthSurvey new.csv") #menerjemah dulu datannya dan mengimpor datannya
data
```
**OUTPUT**

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>gender</th>
      <th>age</th>
      <th>university</th>
      <th>degree_level</th>
      <th>degree_major</th>
      <th>academic_year</th>
      <th>cgpa</th>
      <th>residential_status</th>
      <th>campus_discrimination</th>
      <th>sports_engagement</th>
      <th>...</th>
      <th>study_satisfaction</th>
      <th>academic_workload</th>
      <th>academic_pressure</th>
      <th>financial_concerns</th>
      <th>social_relationships</th>
      <th>depression</th>
      <th>anxiety</th>
      <th>isolation</th>
      <th>future_insecurity</th>
      <th>stress_relief_activities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Female</td>
      <td>17</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Computer Science</td>
      <td>1st year</td>
      <td>3.5-4.0</td>
      <td>On-Campus</td>
      <td>No</td>
      <td>No Sports</td>
      <td>...</td>
      <td>4</td>
      <td>5</td>
      <td>5</td>
      <td>5</td>
      <td>1</td>
      <td>5</td>
      <td>5</td>
      <td>5</td>
      <td>3</td>
      <td>Sleep</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Female</td>
      <td>17</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Computer Science</td>
      <td>1st year</td>
      <td>3.5-4.0</td>
      <td>On-Campus</td>
      <td>No</td>
      <td>No Sports</td>
      <td>...</td>
      <td>4</td>
      <td>4</td>
      <td>4</td>
      <td>5</td>
      <td>3</td>
      <td>4</td>
      <td>4</td>
      <td>5</td>
      <td>2</td>
      <td>Religious Activities</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Male</td>
      <td>17</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Information Technology</td>
      <td>1st year</td>
      <td>0.0-0.0</td>
      <td>Off-Campus</td>
      <td>No</td>
      <td>7+ times</td>
      <td>...</td>
      <td>3</td>
      <td>5</td>
      <td>5</td>
      <td>1</td>
      <td>3</td>
      <td>4</td>
      <td>4</td>
      <td>4</td>
      <td>5</td>
      <td>Outdoor Activities</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Male</td>
      <td>18</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Data Science</td>
      <td>1st year</td>
      <td>2.5-3.0</td>
      <td>Off-Campus</td>
      <td>No</td>
      <td>4-6 times</td>
      <td>...</td>
      <td>4</td>
      <td>3</td>
      <td>4</td>
      <td>4</td>
      <td>4</td>
      <td>3</td>
      <td>4</td>
      <td>4</td>
      <td>2</td>
      <td>Sports and Fitness, Creative Outlets, Online E...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Male</td>
      <td>18</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Data Science</td>
      <td>1st year</td>
      <td>3.5-4.0</td>
      <td>Off-Campus</td>
      <td>No</td>
      <td>No Sports</td>
      <td>...</td>
      <td>5</td>
      <td>3</td>
      <td>1</td>
      <td>1</td>
      <td>3</td>
      <td>1</td>
      <td>2</td>
      <td>2</td>
      <td>1</td>
      <td>Sleep</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>82</th>
      <td>Male</td>
      <td>22</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Data Science</td>
      <td>2nd year</td>
      <td>2.5-3.0</td>
      <td>Off-Campus</td>
      <td>No</td>
      <td>No Sports</td>
      <td>...</td>
      <td>3</td>
      <td>3</td>
      <td>3</td>
      <td>3</td>
      <td>2</td>
      <td>3</td>
      <td>4</td>
      <td>4</td>
      <td>5</td>
      <td>Sleep</td>
    </tr>
    <tr>
      <th>83</th>
      <td>Male</td>
      <td>23</td>
      <td>COMSATS</td>
      <td>Undergraduate</td>
      <td>Computer Science</td>
      <td>3rd year</td>
      <td>2.5-3.0</td>
      <td>Off-Campus</td>
      <td>No</td>
      <td>No Sports</td>
      <td>...</td>
      <td>3</td>
      <td>5</td>
      <td>3</td>
      <td>5</td>
      <td>1</td>
      <td>5</td>
      <td>5</td>
      <td>5</td>
      <td>5</td>
      <td>Sports and Fitness</td>
    </tr>
    <tr>
      <th>84</th>
      <td>Male</td>
      <td>23</td>
      <td>PU</td>
      <td>Undergraduate</td>
      <td>Data Science</td>
      <td>2nd year</td>
      <td>2.5-3.0</td>
      <td>Off-Campus</td>
      <td>Yes</td>
      <td>1-3 times</td>
      <td>...</td>
      <td>3</td>
      <td>3</td>
      <td>4</td>
      <td>1</td>
      <td>4</td>
      <td>3</td>
      <td>3</td>
      <td>2</td>
      <td>3</td>
      <td>Religious Activities, Online Entertainment, Ou...</td>
    </tr>
    <tr>
      <th>85</th>
      <td>Male</td>
      <td>26</td>
      <td>PU</td>
      <td>Postgraduate</td>
      <td>Data Science</td>
      <td>1st year</td>
      <td>2.5-3.0</td>
      <td>On-Campus</td>
      <td>Yes</td>
      <td>1-3 times</td>
      <td>...</td>
      <td>4</td>
      <td>4</td>
      <td>4</td>
      <td>5</td>
      <td>2</td>
      <td>5</td>
      <td>4</td>
      <td>4</td>
      <td>5</td>
      <td>Social Connections, Online Entertainment</td>
    </tr>
    <tr>
      <th>86</th>
      <td>Male</td>
      <td>26</td>
      <td>KUST</td>
      <td>Undergraduate</td>
      <td>Data Science</td>
      <td>4th year</td>
      <td>3.5-4.0</td>
      <td>Off-Campus</td>
      <td>Yes</td>
      <td>1-3 times</td>
      <td>...</td>
      <td>5</td>
      <td>5</td>
      <td>1</td>
      <td>5</td>
      <td>1</td>
      <td>5</td>
      <td>5</td>
      <td>3</td>
      <td>5</td>
      <td>Creative Outlets, Social Connections, Online E...</td>
    </tr>
  </tbody>
</table>
<p>87 rows × 21 columns</p>
</div>

```

print(data.describe()) # Menampilkan statistik deskriptif
```

<img width="625" alt="Screenshot 2024-10-12 at 1 32 19 AM" src="https://github.com/user-attachments/assets/eed5e728-e408-49ef-845d-67395ca34d69">

```
Menampilkan beberapa baris pertama dari data untuk melihat isinya
print(data.head())

```

<img width="641" alt="Screenshot 2024-10-12 at 1 34 08 AM" src="https://github.com/user-attachments/assets/597648ec-76eb-4579-b58d-c4443827a082">

```

Menampilkan informasi umum tentang data
print(data.info())

```

<img width="441" alt="Screenshot 2024-10-12 at 1 35 34 AM" src="https://github.com/user-attachments/assets/49dc666a-7ed8-43cc-b284-2fb5688b8455">

```
Menampilkan jumlah nilai yang hilang dalam setiap kolom
print("\nJumlah Nilai yang Hilang:")
print(data.isnull().sum())

```

<img width="263" alt="Screenshot 2024-10-12 at 1 36 34 AM" src="https://github.com/user-attachments/assets/45173a0a-05f9-4620-9a0b-bbb2056bb906">

```
Menampilkan kolom yang ada di dataset
column_names = data.columns 
print(column_names)

```

<img width="608" alt="Screenshot 2024-10-12 at 2 12 17 AM" src="https://github.com/user-attachments/assets/5a73b0dc-7824-4185-b12a-9589eb04bf32">
 
#### sebelumnya saya akan menjelaskan, mengapa saya menganalisis lagi nilai statistika.karena, saya ingin mencocokkan apakah rumus statistika yang saya pelajari di kampus(seperti count,mean,std,min,25%,50%,75%, dan max). apakah sama dengan proporsi dari data describe. ####

### menghitung rumus Statistik describe ###

```

# Menghitung statistik ringkasan
data2 = data.describe()

# Menampilkan statistik ringkasan
print(data2)

```

<img width="622" alt="Screenshot 2024-10-12 at 1 43 15 AM" src="https://github.com/user-attachments/assets/6d10f615-ea00-4885-8c78-66703ee6bd0b">

```

# Menghitung statistik ringkasan untuk kolom kategorikal
categorical_summary = data.describe(include='object')

# Menampilkan statistik ringkasan untuk kolom kategorikal
print(categorical_summary)

```

<img width="605" alt="Screenshot 2024-10-12 at 1 44 24 AM" src="https://github.com/user-attachments/assets/4b1d05d1-bf4f-454c-995f-62cb43235ad0">

**1. MENGHITUNG MEAN**

```

mean_values = data.mean(numeric_only=True)
print(mean_values)

```

<img width="291" alt="Screenshot 2024-10-12 at 1 46 59 AM" src="https://github.com/user-attachments/assets/9b10f743-a3dc-4634-b1b0-39cec236932e">

```

# mean ini menggunakan perhitungan dengan cara looping. 
mean_values = {}

for column in data.select_dtypes(include=[np.number]).columns:
    mean_values[column] = data[column].mean()

# Menampilkan hasil
for column, mean in mean_values.items():
    print(f"Rata-rata untuk kolom '{column}': {mean}")
```

<img width="477" alt="Screenshot 2024-10-12 at 1 47 52 AM" src="https://github.com/user-attachments/assets/55678745-c8c1-4ca6-91ab-1a066a8a0059">

**kesimpulannya nilai mean antara langsung dan looping memiliki nilai yang sama.**

***2. MENGHITUNG STANDAR DEVIANSI***

```

#menghitung standar deviasi 
std_dev_values = data.std(ddof=1, numeric_only=True)
print(std_dev_values)

```

<img width="263" alt="Screenshot 2024-10-12 at 1 51 20 AM" src="https://github.com/user-attachments/assets/d0f236ed-99f1-4b22-b0ca-a413f0d52f6a">

```

#mean ini menghitung dengan perhitungan secara looping.
# Menghitung standar deviasi untuk setiap kolom numerik menggunakan looping
std_dev_values = {}

for column in data.select_dtypes(include=[np.number]).columns:
    std_dev_values[column] = data[column].std(ddof=1)

# Menampilkan hasil
for column, std_dev in std_dev_values.items():
    print(f"Standar deviasi untuk kolom '{column}': {std_dev}")
```

<img width="545" alt="Screenshot 2024-10-12 at 1 52 36 AM" src="https://github.com/user-attachments/assets/43ce1ec8-6abe-4e92-8762-9dc58effbba4">

***kesimpulannya nilai Standar Deviansi antara langsung dan looping memiliki nilai yang sama.***

***3. MENGHITUNG VARIANS***

```

# menghitung varians
variance_values = data.var(ddof=1, numeric_only=True)
print(variance_values)

```
<img width="291" alt="Screenshot 2024-10-12 at 1 58 31 AM" src="https://github.com/user-attachments/assets/46cee98d-42cb-4414-86a7-de3cc7daec7c">

```

# Menghitung varians untuk menggunakan looping
variance_values = {}

for column in data.select_dtypes(include=[np.number]).columns:
    variance_values[column] = data[column].var(ddof=1)

# Menampilkan hasil
for column, variance in variance_values.items():
    print(f"Varians untuk kolom '{column}': {variance}")

```

<img width="458" alt="Screenshot 2024-10-12 at 1 59 22 AM" src="https://github.com/user-attachments/assets/dd89457c-3967-4ab9-b3f5-7cbddc2af627">

**kesimpulannya nilai Varians antara langsung dan looping memiliki nilai yang sama.**

**4. MENGHITUNG RANGE**

```

# Menghitung nilai maksimum untuk setiap kolom numerik
max_values = data.max()
# Menampilkan nilai maksimum
print(max_values)

```

<img width="589" alt="Screenshot 2024-10-12 at 2 03 15 AM" src="https://github.com/user-attachments/assets/37262882-f37e-43be-8ee7-068746bca3bd">

```

# Menghitung nilai minimum untuk setiap kolom numerik
min_values = data.min()

# Menampilkan nilai minimum
print(min_values)

```

<img width="340" alt="Screenshot 2024-10-12 at 2 05 19 AM" src="https://github.com/user-attachments/assets/5f90ca95-de20-4c6d-8822-59d47f3fa5d5">

**rumus Range adalah data.max - data.min**

```

# Memilih hanya kolom numerik
numeric_data = data.select_dtypes(include='number')

# Menghitung rentang (range) untuk setiap kolom numerik
range_values = numeric_data.max() - numeric_data.min()

# Menampilkan rentang
print(range_values)

```

```

# Memilih hanya kolom numerik
numeric_data = data.select_dtypes(include='number')

# Menghitung rentang (range) untuk setiap kolom numerik
range_values = numeric_data.max() - numeric_data.min()

# Menampilkan rentang
print(range_values)

```

<img width="208" alt="Screenshot 2024-10-12 at 2 08 26 AM" src="https://github.com/user-attachments/assets/a2938459-003c-4a9d-b6af-3ccd8c61ceff">


***5. MENGHITUNG INTERQUARTILE***

Memilih hanya kolom numerik
numeric_data = data.select_dtypes(include='number')

Menghitung persentil 25%, 50%, dan 75%
percentiles = numeric_data.quantile([0.25, 0.50, 0.75])

Menampilkan hasil
print(percentiles)

```

<img width="557" alt="Screenshot 2024-10-12 at 2 13 42 AM" src="https://github.com/user-attachments/assets/9baceaa3-7749-4b86-b989-9a6307881595">

```

**dibikin Looping**

```

Menentukan kolom yang ingin dianalisis
columns_to_analyze = ['academic_workload', 
                       'academic_pressure', 'financial_concerns', 
                       'depression', 'anxiety', 'isolation', 
                       'future_insecurity']

# Membuat dictionary untuk menyimpan hasil
percentiles = {}

# Menghitung persentil untuk setiap kolom
for column in columns_to_analyze:
    # Mengubah kolom menjadi numerik dan mengabaikan nilai non-numerik
    numeric_data = pd.to_numeric(data[column], errors='coerce')
    
    # Menghitung persentil dan menyimpan hasilnya
    percentiles[column] = {
        '25th Percentile': numeric_data.quantile(0.25),
        '50th Percentile (Median)': numeric_data.quantile(0.5),
        '75th Percentile': numeric_data.quantile(0.75)
    }

# Menampilkan hasil
for column, values in percentiles.items():
    print(f"Persentil untuk {column}:")
    for percentile, value in values.items():
        print(f"{percentile}: {value}")
    print()  # Menambah garis kosong antara kolom

```

<img width="609" alt="Screenshot 2024-10-12 at 2 15 24 AM" src="https://github.com/user-attachments/assets/5c0c6a96-d6e2-4766-8fe3-f237427dddf7">

### Eksplorasi data, sajikan data yang mungkin dalam beragam diagram chart ###

***1.  BOX PLOT ***

```

# Membuat boxplot untuk semua kolom numerik dalam DataFrame
plt.figure(figsize=(12, 6))  # Menentukan ukuran gambar
sns.boxplot(data=data.select_dtypes(include=['float64', 'int64']))  # Hanya kolom numerik
plt.xticks(rotation=45)  # Memutar label sumbu x jika perlu
plt.title('Boxplot untuk Semua Kolom Numerik')
plt.show()

```

<img width="739" alt="Screenshot 2024-10-12 at 2 20 08 AM" src="https://github.com/user-attachments/assets/ab8f2f8e-476c-4070-ac47-2fc7129b7174">

Berdasarkan boxplot, terlihat bahwa nilai rata-rata untuk variabel "age" (usia) cenderung lebih tinggi dibandingkan dengan variabel lainnya. Variabel "study_satisfaction" (kepuasan belajar) dan "academic_workload" (beban akademik) juga memiliki nilai rata-rata yang relatif tinggi. Variabel "financial_concerns" (kekhawatiran finansial) memiliki nilai rata-rata yang lebih rendah dibandingkan dengan variabel lainnya.

Dari sini dapat disimpulkan bahwa sebagian besar responden berusia lebih tua, cenderung puas dengan belajar, dan menghadapi beban akademik yang cukup berat. Namun, kekhawatiran finansial cenderung lebih rendah dibandingkan dengan faktor-faktor lainnya.

Namun, perlu dicatat bahwa kesimpulan ini hanya berdasarkan analisis boxplot dan tidak dapat diartikan sebagai fakta yang mutlak. Analisis lebih lanjut diperlukan untuk memahami korelasi antar variabel dan konteks dari data yang digunakan.

***2. HISTOGRAM ***

```

sns.displot(data, kde=False) # digunakan untuk menggambar histogram atau plot distribusi dari data yang diberikan. Ini membantu Anda memahami bagaimana data terdistribusi.

```

<img width="738" alt="Screenshot 2024-10-12 at 2 22 47 AM" src="https://github.com/user-attachments/assets/205a2744-36e9-4ac5-9661-efeb7a19bb68">

Berdasarkan visualisasi, tingkat kepuasan belajar, beban kerja akademik, dan kecemasan paling tinggi, sedangkan ketakutan akan masa depan dan isolasi adalah yang paling rendah.


***3. SCATTERPLOT***

saya mengambil permisalan age dan cgpa untuk membuat scatterplot. metode untuk menghitung rata-rata nilai akademis siswa selama satu periode, biasanya dalam program pendidikan dan dipadukan dennen umur.

```

#Membuat scatter plot
plt.figure(figsize=(12, 8))
sns.scatterplot(x='age', y='cgpa', hue='gender', style='gender', s=100, data=data, palette='deep')

#Menambahkan judul dan label sumbu
plt.title('Scatter Plot antara Age dan CGPA', fontsize=16)
plt.xlabel('Age', fontsize=14)
plt.ylabel('CGPA', fontsize=14)

#Menambahkan grid
plt.grid(True)

#Menampilkan plot
plt.legend(title='Gender', fontsize=12)
plt.show()

``` 
<img width="728" alt="Screenshot 2024-10-12 at 2 29 06 AM" src="https://github.com/user-attachments/assets/39fb64a6-5084-4c64-b2d4-492a37758e1e">

Diagram sebar menunjukkan hubungan antara usia dan IPK untuk mahasiswa pria dan wanita. Dapat dilihat bahwa tidak ada hubungan yang jelas antara usia dan IPK untuk kedua jenis kelamin. Ada sedikit kecenderungan perempuan memiliki IPK lebih tinggi daripada laki-laki. Namun, hal ini dapat terjadi karena kebetulan, karena ukuran sampelnya kecil. Investigasi lebih lanjut dengan ukuran sampel yang lebih besar diperlukan untuk mengonfirmasi tren apa pun.

***4. HEATMAP***

```

#Mengambil hanya kolom numerik
numerical_data = data.select_dtypes(include=['float64', 'int64'])

#Menghitung matriks korelasi
correlation_matrix = numerical_data.corr()

#Membuat heatmap
plt.figure(figsize=(12, 10))
sns.heatmap(correlation_matrix, annot=True, fmt='.2f', cmap='coolwarm', square=True, cbar_kws={"shrink": .8})

#Menambahkan judul
plt.title('Heatmap Korelasi', fontsize=16)
plt.show()

```

<img width="1015" alt="Screenshot 2024-10-12 at 2 35 49 AM" src="https://github.com/user-attachments/assets/b9d3794f-3bea-408c-84d0-49def758d534">

Dari hasil korelasi pada gambar, dapat disimpulkan bahwa:

Usia memiliki korelasi positif yang lemah dengan beban kerja akademik.
Kepuasan belajar memiliki korelasi negatif yang lemah dengan depresi dan kecemasan, serta korelasi positif yang lemah dengan beban kerja akademik.
Tekanan akademik memiliki korelasi positif yang sedang dengan beban kerja akademik, depresi, dan kecemasan.
Kekhawatiran finansial memiliki korelasi positif yang lemah dengan beban kerja akademik, depresi, dan kecemasan.
Hubungan sosial memiliki korelasi negatif yang sedang dengan depresi dan isolasi, serta korelasi positif yang lemah dengan kecemasan.
Depresi memiliki korelasi positif yang kuat dengan kecemasan, isolasi, dan ketidakamanan masa depan.
Kecemasan memiliki korelasi positif yang kuat dengan isolasi dan ketidakamanan masa depan.
Isolasi memiliki korelasi positif yang sedang dengan ketidakamanan masa depan.
Dengan demikian, dapat disimpulkan bahwa beban kerja akademik, tekanan akademik, dan kekhawatiran finansial secara umum berkorelasi positif dengan stres mahasiswa, sedangkan kepuasan belajar berkorelasi negatif dengan stres mahasiswa. Selain itu, hubungan sosial yang baik dapat membantu mengurangi stres, sedangkan depresi, kecemasan, dan isolasi merupakan faktor yang memperburuk stres mahasiswa.

### Lakukan uji korelasi ###


***METODE SPEARMAN***

```
correlation_matrix = numerical_data.corr(method='spearman')
correlation_matrix
```

<img width="777" alt="Screenshot 2024-10-12 at 2 56 01 AM" src="https://github.com/user-attachments/assets/38cbe453-f99b-4011-a2cb-215383f34549">


*** METODE KENDALL ***


```
correlation_matrix = numerical_data.corr(method='kendall')
correlation_matrix

```

<img width="775" alt="Screenshot 2024-10-12 at 2 57 11 AM" src="https://github.com/user-attachments/assets/74a4c1cf-4cb2-4622-9770-e76451ffb164">


#### MEMBUAT PERTANYAAN ####

1. Jika dekan PT ingin mengetahui apakah ada relationship antara age dengan OUTPUT study satisfaction

```

# Menghitung korelasi antara usia dan kepuasan studi
correlation = data['age'].corr(data['study_satisfaction'])
print(f"Korelasi antara Usia dan Kepuasan Studi: {correlation:.2f}")

# Membuat scatter plot
plt.figure(figsize=(10, 6))
sns.scatterplot(x='age', y='study_satisfaction', data=data)
plt.title('Hubungan antara Usia dan Kepuasan Studi', fontsize=16)
plt.xlabel('Usia', fontsize=14)
plt.ylabel('Kepuasan Studi', fontsize=14)
plt.grid(True)
plt.show()

```

<img width="746" alt="Screenshot 2024-10-12 at 2 49 21 AM" src="https://github.com/user-attachments/assets/8a0d7979-938d-4f28-8e7d-41cd55f57125">

2. Jika dekan PT ingin mengetahui apakah ada relationship antara study_satisfaction dengan depression?

```

# Menghitung korelasi antara kepuasan studi dan depresi
correlation = data['study_satisfaction'].corr(data['depression'])
print(f"Korelasi antara Kepuasan Studi dan Depresi: {correlation:.2f}")

# Membuat scatter plot
plt.figure(figsize=(10, 6))
sns.scatterplot(x='study_satisfaction', y='depression', data=data)
plt.title('Hubungan antara Kepuasan Studi dan Depresi', fontsize=16)
plt.xlabel('Kepuasan Studi', fontsize=14)
plt.ylabel('Depresi', fontsize=14)
plt.grid(True)
plt.show()

```

<img width="749" alt="Screenshot 2024-10-12 at 2 50 41 AM" src="https://github.com/user-attachments/assets/00b6f6ca-32d7-4742-8eac-654d24b2a7cd">
