---
date: 2026-12-27 20:32:00 +0700
title: Tema pada kustomisasi
group: TailwindCSS
sorts: 1
terms: programming
owner: Naura Tsabita
description: menjelaskan Tema pada tailwind
---

# General
tema konfigurasi merupakan bagian dari Tailwind CSS yang digunakan untuk mengatur tampilan dan desain sebuah website. Pengaturannya dilakukan melalui file tailwind.config.js. Di dalam bagian theme, pengembang dapat menentukan warna, jenis dan ukuran tulisan, ukuran jarak, batas responsif (breakpoints), bentuk sudut, serta pengaturan tampilan lainnya.

Tailwind CSS sebenarnya sudah menyediakan pengaturan tema bawaan (default theme), sehingga tidak harus membuat semuanya dari awal. Namun, pengaturan tersebut bisa diubah atau ditambahkan sesuai kebutuhan website. Misalnya, jika warna bawaan dirasa kurang cocok, warna tersebut dapat diganti dengan warna pilihan sendiri. Dengan begitu, tampilan website bisa memiliki desain yang lebih konsisten.

# Attribute
1. **screens** Mengatur ukuran layar yang digunakan sebagai batas perubahan tampilan website agar responsif.
2. **colors**	Menentukan kumpulan warna yang dapat digunakan pada teks, latar belakang, dan garis tepi.
3. **spacing**	Mengatur ukuran jarak dan ukuran elemen, seperti padding, margin, width, dan height.
4. **fontFamily**	Menentukan jenis huruf yang digunakan pada website.
5. **fontSize**	Mengatur ukuran tulisan.
6. **fontWeight**	Mengatur ketebalan tulisan.
7. **borderRadius**	Mengatur tingkat kelengkungan sudut pada elemen.
8. **boxShadow**	Mengatur efek bayangan pada elemen.
9. **opacity**	Mengatur tingkat transparansi suatu elemen.
10. **animation**	Menentukan pengaturan animasi yang digunakan pada elemen.

# Contoh
## Mengatur warna website
```
// tailwind.config.js
module.exports = {
  theme: {
    colors: {
      navy: '#172554',
      cream: '#FFF7ED',
      green: '#15803D',
      white: '#FFFFFF',
    }
  }
}
```

## Mengatur ukuran layar
```
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      'sm': '500px',
      'md': '800px',
      'lg': '1100px',
      'xl': '1400px',
    }
  }
}
```

## Menambahkan ukuran jarak
```
// tailwind.config.js
module.exports = {
  theme: {
    spacing: {
      '5': '1.25rem',
      '10': '2.5rem',
      '15': '3.75rem',
      '20': '5rem',
    }
  }
}
```

## Mengatur jenis dan ukuran tulisan
```
// tailwind.config.js
module.exports = {
  theme: {
    fontFamily: {
      sans: ['Arial', 'sans-serif'],
      serif: ['Georgia', 'serif'],
    },
    fontSize: {
      sm: '14px',
      base: '16px',
      lg: '20px',
      xl: '24px',
    }
  }
}
```

## Menambahkan ukuran sudut
```
// tailwind.config.js
module.exports = {
  theme: {
    borderRadius: {
      'sm': '4px',
      'md': '10px',
      'lg': '18px',
      'xl': '25px',
      'full': '9999px',
    }
  }
}
```

# Keamanan dan privasi 
tema konfigurasi pada dasarnya hanya digunakan untuk mengatur tampilan website, seperti warna, ukuran tulisan, jarak, dan bentuk elemen. Pengaturan ini tidak secara langsung mengelola data pribadi pengguna maupun sistem keamanan website.

# Rangkaian teknis
- `theme` digunakan ketika ingin mengganti pengaturan bawaan Tailwind CSS. Jika suatu properti diubah secara langsung, nilai bawaan untuk properti tersebut akan digantikan.
- `theme.extend` digunakan ketika ingin menambahkan pengaturan baru tanpa menghilangkan nilai bawaan yang sudah tersedia.
- 
# Kompatibilitas
tema konfigurasi menggunakan file tailwind.config.js dan sesuai dengan struktur Tailwind CSS V2. Konfigurasi ini dapat digunakan untuk mengatur warna, ukuran tulisan, jarak, dan tampilan responsif. Jika digunakan pada versi Tailwind yang lebih baru, perlu menyesuaikan kembali aturan konfigurasinya.

# Refrensi
Tailwind Labs. (n.d.). *Theme configuration*. Tailwind CSS. https://v2.tailwindcss.com/docs/theme
