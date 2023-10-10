contain high concept, mechanics, and dynamics.

# Conceptual Design
## High Concept Statement
Galah Asin is a top down strategy-based game where players is a striker who need to reach the finish goal while avoiding its defender. The game is set in a 2 square width and a height of a customized amount of square. Each square is defended by 1 or 2 defenders who can only move in a set line which is the side square. The player must pierce through the defenders line and reach to the finish goal.

## Goals
1. Pemain dapat merasakan permainan tradisional gobak-sodor.
   1. pemain harus mencapain finish goal.
   2. pemain harus menghindari penghadang.
   3. penghadang harus dapat menghadang pergerakan pemain.
   4. penghadang hanya mampu bergerak pada sumbu sumbu tertentu.
   5. apabila pemain tertangkap penghadang, pemain dinyatakan kalah.
   6. apabila pemain berhasil sampai finis goal, pemain dinyatakan menang.

2. Pemain dapat menikmati sensasi bermain game arcade.
   1. visualisasi berupa layar arcade mechine.
   2. mekanik sederhana.
   3. terdapat score boarding.
   4. once play gameplay.

# Solution
## Gobak-Sodor requirement
game memiliki 2 actor yang menginterpretasikan sebagai pemain A.K.A Striker dan Defender. dengan keteranga sebagai berikut
### 1. Striker
Striker adalah actor yang digerakan oleh player untuk menyelesaikan permainan.
### 2. Defender
Defender adalah actor yang digerakan oleh komputer, meliliki pergerakan terbatas pada sumbu tertentu.
### ...
terdapat constrain lain untuk mendukung variasi dari permainan
### Axis Line
merupakan sumbu gerak dari Defender untuk menghalangi pergerakan Striker
### Wall
Merupakan Boundary dari permainan, memberikan bentuk pada area permainan.
### Checkpoint
Dapat berupa finish line maupun start poin dari permainan, dan meripakan satu faktor dalam perhitungan skor
### Score Board
menampilkan riwayat dari permainan, berdasarkan banyak skor yang didapatkan

## Mekanik
untuk mendukung requirement di atas, dikembangkan fitur fitur yang dapat digunakan player untuk menyelesaikan game, sebagai berikut.
### 4d movement
player dapat bergerak ke 4 arah, kanan-kiri & atas-bawah.
### dash
player dapat melakukan percepatan dalam waktu singkat, memberikan nya sebuah gerakan yang cepat dalam waktu singkat. dash membutuhkan cooldown untuk melakukan dash legi
### bounch
memantulkan pergerakan player ketik memiliki momentum dengan besar tertentu.

## Dynamik
supaya game tidak membosankan seiring berjalan waktu dan peningkatan kemampuan player, kesulitan level akan ditingkatkan secara pertahab dengan cara meningkatkatkan kesulitan level berdasarkan kemampuan dan komponent dynamik sebagai berikut:
### durability
ketahanan player terhadap lama gameplay. Cara mengeksekusian komponen dynamik ini adalah sebagai berikut:
- penambahan panjang level; faktor jarak yang perlu di tempuh player dari start menuju finis.
- slow progress level; faktor rintangan yang menghambat progress player.
### complexity
tingkat kerumitan level yang menguji kemampuan problem solves player. Cara mengeksekusian komponen dynamik ini adalah sebagai berikut:
- penambahan defender; jumlah defender per-area level.
- variasi axis line; perubahan pola axis menjadi bentuk yang lebih complex.
- variasi wall; blok wall menciptakan area level dengan bentuk lebih komplex, mempersempit solusi untuk menyelesaikan permainan.
### agility
kelincahan dalam menyelesaikan level dan menghindari defender. Cara mengeksekusian komponen dynamik ini adalah sebagai berikut:
- penambahan kecepatan terhadap defender; faktor kelincahan defender dalam menghadang, kecepatan bergerak, serta respon defender terhadap pergerakan player.
- time limit dalam suatu level; pembatasan terhadap gameplay player, menuntuk untuk player menyelesaikan level secepat mungkin