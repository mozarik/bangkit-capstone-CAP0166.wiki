## Alur Kerja
Jadi alur kerja yang akan kita temui pada project ini adalah alur kerja dari Github workflow dengan sedikit modifikasi pada penamaan branch

Pada project ini terdapat `Project Board` yang akan kita gunakan untuk melihat progress dan menempatkan individu pada issue tertentu.

Untuk workflow pada github kita akan menetapkan 2 utama yaitu

* Main
* Develop

Main branch adalah produk deployable yang sudah melewati testing pada setiap unit source code dan software nya.
Develop branch adalah branch yang akan kita gunakan untuk melakukan developmen baik dari sisi backend dan front end

Setiap Push dan Pull request pada Develop dan Main branch akan dibuatkan Github action yang akan ditentukan flow nya untuk mendapatkan deployable apps yang dapat kita langsung install atau gunakan. Dan juga akan dilakukan code review. ketika Continous Integration nya berhasil.


Untuk melihat visualisasi alur kerja grafik branch dapat dilihat pada gambar dibawah ini.
![Github-workflow-visualization](https://github.com/mozarik/bangkit-capstone-CAP0166/blob/main/assets/git-workflow.png)

## Meet, and Retrospective
Setiap minggu kita akan melakukan meeting setidaknya 2-3x Meeting yang dinamakan **Stand-up**. Dan 1x Meeting ketika sudah mendapatkan deployable apps yang dinamakan **Retrospective**.

Pada Stand-up kita akan membahas hal berikut :

1. Apa yang sedang sudah kerjakan pada hari kemarin.
2. Apa yang bakal kamu kerjakan hari ini.
3. Any blockers ? Ada yang menghambat mu untuk melakukan kerjaan yang kamu lakukan ?


