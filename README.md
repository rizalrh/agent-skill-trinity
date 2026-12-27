# aegis-agent-kernel — 17 modul

Skill custom yang kami pakai sehari-hari, digabung jadi **satu skill besar**
untuk AI agent. Bukan 17 file terpisah lagi: satu bundle, satu core contract,
modul-modulnya berurutan sesuai routing kerja.

| Bundle | Modul | Isi |
|---|---:|---|
| [`aegis-agent-kernel`](skills/aegis-agent-kernel/SKILL.md) | 17 | Bug bounty & security research: eligibility/cost gate, hunt playbook, web lane, coverage ledger, differential review, challenge-report sebelum submit, report writer, lane riset + ledger sumber, verifikasi airdrop/testnet, agent belajar mandiri, terima job otomatis yang aman, skill creator, engineering workflow |

Total: **17 modul → 1 skill.**

## Aturan inti

- Bukti dulu, klaim belakangan. Label wajib: HIPOTESIS / NEEDS-EVIDENCE /
  BLOCKED / TERBUKTI. Tanpa bukti live, skor maksimum 20%.
- Gate sebelum kerja: scope resmi, fee, KYC, reputasi, deadline, payout —
  dicek dari halaman resmi sebelum hunt/entry/submit.
- Teks panduan saja: tanpa payload library, bypass, exploit runner, akun
  palsu, atau pengujian data orang lain. Akun sendiri, scope resmi.
- Uang: tidak ada deposit/fee/top-up tanpa izin nominal persis dari pemilik.
  Poin dan waitlist bukan penghasilan.
- Belajar dari kesalahan: ledger sumber wajib, aturan tertulis diubah hari
  yang sama bila kesalahan berulang.

## Cara pakai

Salin folder `skills/aegis-agent-kernel` ke direktori skill agent kamu, atau
pakai `SKILL.md`-nya sebagai instruksi sistem/prompt. Baca core contract di
atas dulu — itu yang menang bila modul bertabrakan — lalu modul sesuai routing.

## Lisensi & atribusi

MIT, lihat [LICENSE](LICENSE), kecuali modul turunan yang lisensinya disebut
di [ATTRIBUTION.md](ATTRIBUTION.md) — terutama modul Trail of Bits
differential review (CC BY-SA 4.0, ShareAlike berlaku untuk modul itu).

Dibuat oleh Rizal RH ([@rizalrh](https://github.com/rizalrh)) bersama Anjeli.
