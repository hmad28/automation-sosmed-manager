# Automation Social Media Manager

> Sistem multi-agent berbasis **OpenClaw** + **Repliz** untuk automasi pengelolaan media sosial (Instagram & Threads) melalui Telegram.

---

## Daftar Isi

- [Overview](#overview)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Tech Stack](#tech-stack)
- [Agent Breakdown](#agent-breakdown)
  - [CS Agent (Onboarding)](#1-cs-agent-onboarding)
  - [Caption Agent](#2-caption-agent)
  - [Scheduler Agent](#3-scheduler-agent)
  - [Repliz (Reply Handler)](#4-repliz-reply-handler)
  - [Notif Agent](#5-notif-agent)
- [Flow Diagram](#flow-diagram)
- [Data Model](#data-model)
- [Setup & Konfigurasi](#setup--konfigurasi)
- [Environment Variables](#environment-variables)
- [Roadmap](#roadmap)

---

## Overview

Sistem ini memungkinkan user (pemilik bisnis) untuk mengelola akun media sosial mereka **cukup lewat chat di Telegram**. Tanpa perlu buka Instagram/Threads langsung, user bisa:

1. Setup profil bisnis (tone, FAQ, produk)
2. Upload foto → otomatis generate caption + hashtag
3. Jadwalkan posting ke Threads/Instagram
4. Auto-reply komentar sesuai konteks bisnis
5. Dapat notifikasi kalau ada komentar penting/komplain

Semua dihandle oleh tim AI agent yang saling koordinasi menggunakan **OpenClaw** sebagai orchestrator.

---

## Arsitektur Sistem

```
┌──────────────────────────────────────────────────────────────────────┐
│                          TELEGRAM (User Interface)                     │
└───────────────────────────────────┬──────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     OPENCLAW GATEWAY SERVER                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │  CS Agent   │  │Caption Agent│  │Scheduler Ag.│  │ Notif Agent│ │
│  │             │  │             │  │             │  │            │ │
│  │ SOUL.md     │  │ SOUL.md     │  │ SOUL.md     │  │ SOUL.md    │ │
│  │ memory/     │  │ memory/     │  │ memory/     │  │ memory/    │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘ │
└─────────┼────────────────┼────────────────┼────────────────┼────────┘
          │                │                │                │
          ▼                ▼                ▼                ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        SHARED SERVICES                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────┐  │
│  │  Database   │  │  File Store  │  │      Repliz API Bridge      │  │
│  │ (Supabase/  │  │ (S3/Cloud)  │  │  ┌─────────┐ ┌───────────┐ │  │
│  │  Postgres)  │  │             │  │  │Instagram│ │  Threads  │ │  │
│  └─────────────┘  └─────────────┘  │  └─────────┘ └───────────┘ │  │
│                                     └─────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Teknologi | Keterangan |
|-------|-----------|------------|
| **Multi-Agent Orchestrator** | [OpenClaw](https://openclaw.im/) | Open-source AI agent framework, routing, agentic loop, identity via SOUL.md |
| **Social Media Bridge** | [Repliz](https://playbooks.com/skills/openclaw/skills/repliz) | API bridge untuk posting, scheduling, dan reply management ke Instagram & Threads |
| **User Interface** | Telegram Bot API | Chat-based interface, kirim foto & perintah |
| **LLM Provider** | OpenAI GPT-4o / Anthropic Claude | Caption generation, vision analysis, reply generation |
| **Vision Model** | GPT-4o Vision / Claude Vision | Analisa gambar untuk generate caption yang relevan |
| **Database** | Supabase (PostgreSQL) | Simpan profil bisnis, FAQ, produk, jadwal, history |
| **File Storage** | Supabase Storage / S3 | Simpan foto/media yang di-upload user |
| **Job Queue** | BullMQ / node-cron | Scheduling post di waktu tertentu |
| **Runtime** | Node.js / TypeScript | Backend service |

---

## Agent Breakdown

### 1. CS Agent (Onboarding)

**Role:** Menjadi "Customer Service" yang meng-onboard user baru dan menyimpan konteks bisnis mereka.

**SOUL.md Identity:**
```markdown
# CS Agent - Business Onboarding Specialist

## Personality
- Ramah, profesional, bahasa Indonesia casual tapi sopan
- Proaktif bertanya untuk melengkapi profil bisnis

## Responsibilities
- Onboarding bisnis baru (nama, kategori, target audience)
- Collect tone of voice (formal/casual/playful/dll)
- Simpan FAQ bisnis
- Simpan katalog produk/jasa
- Update profil kapan pun user minta perubahan
```

**Capabilities:**
| Fitur | Detail |
|-------|--------|
| Onboarding Flow | Guided conversation untuk setup profil bisnis |
| Tone Setup | Simpan preferred tone (formal, santai, quirky, dll) |
| FAQ Manager | CRUD FAQ yang sering ditanya customer |
| Produk Manager | Simpan nama produk, harga, deskripsi singkat |
| Context Store | Semua data disimpan di DB + agent memory |

**Trigger:** User pertama kali chat / ketik `/setup` / `/edit_profile`

---

### 2. Caption Agent

**Role:** Menerima foto/deskripsi dari user, analisa gambar dengan vision model, lalu generate caption + hashtag yang sesuai tone bisnis.

**SOUL.md Identity:**
```markdown
# Caption Agent - Creative Content Writer

## Personality
- Kreatif, up-to-date dengan tren sosmed
- Adaptif terhadap tone bisnis yang sudah di-setup

## Responsibilities
- Analisa gambar menggunakan vision model
- Generate caption sesuai tone bisnis
- Suggest hashtag yang relevan dan trending
- Revisi caption berdasarkan feedback user
```

**Capabilities:**
| Fitur | Detail |
|-------|--------|
| Image Analysis | Vision model baca konteks gambar (produk, suasana, warna, dll) |
| Caption Generation | Generate 2-3 opsi caption sesuai tone |
| Hashtag Research | Suggest 10-15 hashtag campuran (niche + trending) |
| Multi-format | Support carousel caption, single post, reels caption |
| Revision Loop | User bisa minta revisi sampai puas |

**Trigger:** User kirim foto / ketik `/caption`

**Flow:**
```
User kirim foto + deskripsi opsional
        ↓
Vision Model analisa gambar
        ↓
Ambil context bisnis dari DB (tone, produk, audience)
        ↓
Generate 2-3 opsi caption + hashtag
        ↓
User pilih / minta revisi
        ↓
Final caption siap dijadwalkan
```

---

### 3. Scheduler Agent

**Role:** Menjadwalkan posting ke Threads/Instagram di waktu yang ditentukan user, via Repliz API.

**SOUL.md Identity:**
```markdown
# Scheduler Agent - Post Timing Optimizer

## Personality
- Terorganisir, precise, reliable
- Suggest waktu optimal posting berdasarkan engagement data

## Responsibilities
- Jadwalkan post ke Threads & Instagram
- Manage queue posting
- Suggest best time to post
- Konfirmasi sebelum publish
```

**Capabilities:**
| Fitur | Detail |
|-------|--------|
| Schedule Post | Set tanggal & jam posting |
| Best Time Suggest | Rekomendasi waktu optimal |
| Queue Management | Lihat, edit, cancel jadwal |
| Multi-platform | Post ke Threads & Instagram sekaligus |
| Confirmation | Kirim preview sebelum publish |

**Repliz Integration:**
```
Scheduler Agent
      ↓
Repliz API call:
  POST /schedules
  {
    "platform": "threads" | "instagram",
    "content": "caption text",
    "media_url": "https://...",
    "scheduled_at": "2025-01-15T19:00:00+07:00",
    "hashtags": ["#tag1", "#tag2"]
  }
      ↓
Repliz handle OAuth + platform-specific formatting
      ↓
Post published at scheduled time
```

**Trigger:** User ketik `/post` atau setelah caption di-approve

---

### 4. Repliz (Reply Handler)

**Role:** Monitoring dan auto-reply komentar di postingan menggunakan konteks bisnis yang sudah di-setup.

**Mechanism:**
```
Repliz Webhook / Polling
        ↓
Komentar baru masuk
        ↓
Classify komentar:
  ├── Pertanyaan umum → Auto-reply dari FAQ
  ├── Pertanyaan produk → Reply dengan info produk
  ├── Pujian/positif → Reply dengan ucapan terima kasih
  ├── Komplain/negatif → Escalate ke Notif Agent
  └── Spam/irrelevant → Ignore / hide
        ↓
Generate reply sesuai tone bisnis
        ↓
POST via Repliz API → Reply ter-publish
```

**Capabilities:**
| Fitur | Detail |
|-------|--------|
| Comment Monitoring | Real-time monitoring via webhook |
| Smart Classification | Kategorisasi komentar otomatis |
| Context-Aware Reply | Reply berdasarkan FAQ + tone bisnis |
| Escalation | Forward komplain ke Notif Agent |
| Reply Approval (opsional) | Mode manual: kirim draft reply ke user dulu |

**Repliz API Usage:**
```
# Fetch new comments
GET /comments?platform=threads&since=<timestamp>

# Post reply
POST /comments/{comment_id}/reply
{
  "text": "Terima kasih kak! Untuk info lengkap bisa DM ya 😊"
}
```

---

### 5. Notif Agent

**Role:** Mengirim notifikasi ke user via Telegram ketika ada hal penting yang butuh perhatian.

**SOUL.md Identity:**
```markdown
# Notif Agent - Alert & Notification Manager

## Personality
- Ringkas, to-the-point, informatif
- Hanya ganggu user kalau memang penting

## Responsibilities
- Kirim alert untuk komplain/komentar negatif
- Notif pertanyaan yang tidak bisa di-handle otomatis
- Report harian (opsional): engagement summary
- Reminder jadwal posting yang akan datang
```

**Capabilities:**
| Fitur | Detail |
|-------|--------|
| Complaint Alert | Instant notif kalau ada komplain |
| Unanswered Questions | Alert kalau ada pertanyaan di luar FAQ |
| Daily Report | Summary engagement (likes, comments, reach) |
| Schedule Reminder | Reminder 30 menit sebelum post terjadwal |
| DM Alert | Notif kalau ada DM penting |

**Notification Format:**
```
🚨 KOMPLAIN BARU

Platform: Threads
Post: "Promo Weekend Sale..."
Komentar: "Barangnya belum sampai sudah 2 minggu!"
User: @customer123

Mau reply langsung? Ketik /reply atau biarkan saya handle.
```

---

## Flow Diagram

### Happy Path - Dari Onboarding Sampai Post

```
[Day 1: Onboarding]
User: "Halo, mau setup bisnis"
  → CS Agent aktif
  → Tanya nama bisnis, kategori, tone, produk
  → Simpan ke DB

[Day 2+: Posting]
User: *kirim foto produk* "ini produk baru, posting besok jam 7 pagi"
  → Caption Agent aktif
  → Vision model analisa foto
  → Generate caption + hashtag
  → User approve
  → Scheduler Agent aktif
  → Schedule via Repliz API untuk besok 07:00 WIB

[Besok 07:00]
  → Scheduler trigger
  → Repliz publish ke Threads/Instagram
  → Notif Agent: "✅ Post berhasil dipublish!"

[Ongoing]
  → Komentar masuk di post
  → Repliz detect & classify
  → Auto-reply yang bisa dihandle
  → Escalate yang perlu perhatian ke Notif Agent
  → User dapat notifikasi di Telegram
```

---

## Data Model

### Business Profile
```sql
CREATE TABLE business_profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  telegram_user_id BIGINT UNIQUE NOT NULL,
  business_name VARCHAR(255),
  category VARCHAR(100),
  tone VARCHAR(50),           -- formal, casual, playful, professional
  target_audience TEXT,
  instagram_handle VARCHAR(100),
  threads_handle VARCHAR(100),
  repliz_account_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### Products
```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES business_profiles(id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(12,2),
  category VARCHAR(100),
  image_url TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### FAQ
```sql
CREATE TABLE faqs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES business_profiles(id),
  question TEXT NOT NULL,
  answer TEXT NOT NULL,
  category VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Scheduled Posts
```sql
CREATE TABLE scheduled_posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES business_profiles(id),
  platform VARCHAR(20) NOT NULL,  -- 'threads', 'instagram'
  caption TEXT NOT NULL,
  hashtags TEXT[],
  media_urls TEXT[],
  scheduled_at TIMESTAMP NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',  -- pending, published, failed, cancelled
  repliz_post_id VARCHAR(255),
  published_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Comment History
```sql
CREATE TABLE comment_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES business_profiles(id),
  post_id UUID REFERENCES scheduled_posts(id),
  platform VARCHAR(20),
  platform_comment_id VARCHAR(255),
  commenter_username VARCHAR(100),
  comment_text TEXT,
  classification VARCHAR(50),  -- question, praise, complaint, spam
  reply_text TEXT,
  replied_at TIMESTAMP,
  escalated BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## Setup & Konfigurasi

### Prerequisites

- Node.js >= 20
- PostgreSQL (atau Supabase account)
- Telegram Bot Token
- OpenClaw installed & configured
- Repliz API credentials
- OpenAI / Anthropic API key

### Project Structure

```
automation-sosmed-manager/
├── agents/
│   ├── cs-agent/
│   │   ├── SOUL.md
│   │   ├── memory/
│   │   └── skills/
│   ├── caption-agent/
│   │   ├── SOUL.md
│   │   ├── memory/
│   │   └── skills/
│   ├── scheduler-agent/
│   │   ├── SOUL.md
│   │   ├── memory/
│   │   └── skills/
│   ├── repliz-handler/
│   │   ├── config.yaml
│   │   └── rules/
│   └── notif-agent/
│       ├── SOUL.md
│       ├── memory/
│       └── skills/
├── gateway/
│   ├── router.ts            # Route messages ke agent yang tepat
│   ├── telegram-adapter.ts  # Telegram Bot integration
│   └── middleware/
├── services/
│   ├── repliz-client.ts     # Repliz API wrapper
│   ├── vision-service.ts    # Image analysis
│   ├── scheduler-service.ts # Job queue management
│   └── db.ts                # Database connection
├── shared/
│   ├── types.ts
│   ├── constants.ts
│   └── utils.ts
├── migrations/              # Database migrations
├── docker-compose.yml
├── .env.example
├── package.json
└── README.md
```

### Quick Start

```bash
# 1. Clone repo
git clone https://github.com/hmad28/automation-sosmed-manager.git
cd automation-sosmed-manager

# 2. Install dependencies
npm install

# 3. Setup environment
cp .env.example .env
# Edit .env dengan credentials kamu

# 4. Run database migrations
npm run migrate

# 5. Start OpenClaw gateway
npm run dev

# 6. Register Telegram webhook
npm run setup:webhook
```

---

## Environment Variables

```env
# Telegram
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_WEBHOOK_URL=https://your-domain.com/webhook

# OpenClaw
OPENCLAW_GATEWAY_PORT=3000
OPENCLAW_MODEL_PROVIDER=openai  # atau anthropic

# LLM
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# Repliz
REPLIZ_ACCESS_KEY=your_repliz_access_key
REPLIZ_SECRET_KEY=your_repliz_secret_key

# Database
DATABASE_URL=postgresql://user:pass@host:5432/sosmed_manager

# Storage
STORAGE_BUCKET=media-uploads
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=your_anon_key

# Scheduling
TIMEZONE=Asia/Jakarta
```

---

## Roadmap

### Phase 1 - MVP (Current Sprint)
- [x] Project setup & architecture
- [ ] CS Agent: basic onboarding flow
- [ ] Caption Agent: single image → caption generation
- [ ] Scheduler Agent: basic scheduling via Repliz
- [ ] Telegram bot integration

### Phase 2 - Core Features
- [ ] Vision model integration untuk analisa gambar
- [ ] Repliz reply handler: auto-reply komentar
- [ ] Notif Agent: complaint alerts
- [ ] Multi-image/carousel support

### Phase 3 - Advanced
- [ ] Analytics dashboard (engagement tracking)
- [ ] A/B testing captions
- [ ] Best time to post optimizer
- [ ] Multi-account support (manage beberapa bisnis)
- [ ] Instagram Reels caption & scheduling

### Phase 4 - Scale
- [ ] White-label solution
- [ ] Team collaboration (multiple admin)
- [ ] Billing & subscription management
- [ ] Custom AI model fine-tuning per bisnis

---

## Kontribusi

1. Fork repo ini
2. Buat branch fitur (`git checkout -b feature/nama-fitur`)
3. Commit perubahan (`git commit -m "feat: deskripsi"`)
4. Push ke branch (`git push origin feature/nama-fitur`)
5. Buat Pull Request

---

## Tim

Dikembangkan oleh tim **hmad28** untuk automasi social media management berbasis AI.

---

## Lisensi

MIT License - Lihat [LICENSE](LICENSE) untuk detail.
