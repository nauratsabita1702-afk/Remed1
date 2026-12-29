---
date: 2026-12-29 04:05:00 +0700
title: Tema pada kustomisasi
group: TailwindCSS
sorts: 1
terms: programming
owner: Naura Tsabita
description: menjelaskan Tema pada tailwind
---

# General
## Definisi
Breakpoints merupakan fitur dalam Tailwind CSS yang digunakan untuk mengatur tampilan website agar bisa menyesuaikan ukuran layar perangkat. Dengan adanya breakpoints, tampilan website dapat dibuat berbeda ketika dibuka melalui handphone, tablet, laptop, maupun komputer. Pengaturan ini membantu agar isi website tetap terlihat rapi dan nyaman digunakan pada berbagai ukuran layar.

Dalam Tailwind CSS, breakpoints diatur melalui bagian theme.screens pada file tailwind.config.js. Setiap breakpoint memiliki nama dan ukuran layar tertentu. Secara default, Tailwind CSS menyediakan lima ukuran breakpoint, yaitu sm, md, lg, xl, dan 2xl.

# Attribute
1. **theme.screens**	Digunakan untuk menentukan breakpoint atau batas ukuran layar yang akan digunakan dalam website.
2. **sm** Mengatur tampilan ketika lebar layar minimal 640px.
3. **md**	Mengatur tampilan ketika lebar layar minimal 768px.
4. **lg**	Mengatur tampilan ketika lebar layar minimal 1024px.
5. **xl**	Mengatur tampilan ketika lebar layar minimal 1280px.
6. **2xl**	Mengatur tampilan ketika lebar layar minimal 1536px.
7. **extend.screens**	Digunakan untuk menambahkan breakpoint baru tanpa menghapus pengaturan bawaan.
8. **min**	Menentukan batas minimal ukuran layar.
9. **max**	Menentukan batas maksimal ukuran layar.
10. **raw**	Digunakan untuk membuat media query dengan kondisi tertentu, misalnya orientasi layar atau tampilan cetak.

# Contoh
## Mengatur breakpoint bawaan
```
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      'sm': '640px',
      'md': '768px',
      'lg': '1024px',
      'xl': '1280px',
      '2xl': '1536px',
    }
  }
}
```

## Menggunakan nama perangkat sebagai breakpoint
```
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      'tablet': '640px',
      'laptop': '1024px',
      'desktop': '1280px',
    }
  }
}
```

## Menambahkan breakpoint baru
```
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      screens: {
        '3xl': '1600px',
      },
    },
  },
}
```

## Menggunakan max-width breakpoint
```
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      '2xl': {'max': '1535px'},
      'xl': {'max': '1279px'},
      'lg': {'max': '1023px'},
      'md': {'max': '767px'},
      'sm': {'max': '639px'},
    }
  }
}
```

## Mengatur tampilan khusus untuk print
```
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      screens: {
        'print': {'raw': 'print'},
      }
    }
  }
}
```

# Keamanan dan privasi
Breakpoints pada Tailwind CSS digunakan untuk mengatur tampilan website berdasarkan ukuran layar, bukan untuk mengelola keamanan atau melindungi data pengguna. Oleh karena itu, fitur ini tidak secara langsung menyediakan perlindungan terhadap informasi pribadi maupun serangan pada website.

Penggunaan breakpoints juga tidak boleh dijadikan cara untuk menyembunyikan informasi penting yang seharusnya dilindungi.

# ringkasan teknis 
Pengaturan breakpoints perlu diperhatikan karena setiap ukuran layar memiliki aturan yang berbeda. Jika menggunakan min-width, ukuran breakpoint harus disusun dari yang terkecil hingga terbesar. Sebaliknya, jika menggunakan max-width, urutannya perlu disusun dari yang terbesar hingga terkecil.

Selain itu, penggunaan extend memiliki ketentuan tersendiri. Fitur ini cocok untuk menambahkan breakpoint baru dengan ukuran lebih besar.

# Kompatibilitas
Breakpoints pada Tailwind CSS v2 bekerja dengan memanfaatkan CSS Media Queries. Fitur ini dapat digunakan pada browser yang mendukung media queries CSS.

# Refrensi
Tailwind CSS. (n.d.). *Breakpoints*. Tailwind CSS v2. https://v2.tailwindcss.com/docs/breakpoints
