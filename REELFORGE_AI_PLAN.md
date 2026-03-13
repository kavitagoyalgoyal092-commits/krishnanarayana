# 🎬 ReelForge AI - Implementation Plan

## Project Overview
Build an AI-powered short video generation platform that creates YouTube Shorts, Instagram Reels, and TikTok-style videos from text prompts.

## Core Features (MVP)

### 1. Video Generation Flow
```
User Input → Script Generation → Scene Breakdown → Asset Generation → Video Assembly → Export
```

### 2. Key Components

**Frontend**:
- Video generation form
- Options selector (tone, language, voice, length)
- Progress tracker
- Preview player
- Export/download

**Backend (Edge Functions)**:
- `generate-script` - Create viral script with hooks
- `generate-scenes` - Break script into scenes
- `generate-scene-assets` - Create images/videos for scenes
- `generate-voiceover` - Create AI voiceover
- `generate-captions` - Create subtitles
- `assemble-video` - Combine all assets
- `export-video` - Final MP4 export

**Database Tables**:
- `projects` - User video projects
- `videos` - Generated videos
- `scenes` - Scene breakdown
- `assets` - Images, audio, video clips

### 3. API Integration

| API | Purpose | Usage |
|-----|---------|-------|
| LLM (Gemini 2.5) | Script generation | Generate viral scripts with hooks |
| Image Generation | Scene visuals | Create images for each scene |
| Text-to-Video | Video clips | Generate video from text |
| Image-to-Video | Animate scenes | Convert images to video |
| Text-to-Speech | Voiceover | AI voice narration |
| Speech-to-Text | Captions | Auto subtitle generation |

### 4. Implementation Phases

**Phase 1: Database & Core UI** ✅
- Create database schema
- Build video generation form
- Setup project structure

**Phase 2: Script Generation** ✅
- LLM integration
- Hook generation
- Scene breakdown logic

**Phase 3: Asset Generation** ✅
- Image generation per scene
- Voiceover generation
- Caption generation

**Phase 4: Video Assembly** ✅
- Combine assets
- Basic video export
- Download functionality

**Phase 5: Polish & Features** 🔄
- Preview player
- Progress tracking
- Error handling
- Advanced features

## Technical Architecture

### Frontend Components
```
src/
├── pages/
│   └── VideoGeneratorPage.tsx
├── components/
│   ├── video/
│   │   ├── VideoGenerationForm.tsx
│   │   ├── VideoPreview.tsx
│   │   ├── ProgressTracker.tsx
│   │   └── ExportOptions.tsx
│   └── ui/
│       └── (shadcn components)
└── db/
    └── api.ts (video CRUD operations)
```

### Edge Functions
```
supabase/functions/
├── generate-script/
├── generate-scenes/
├── generate-scene-assets/
├── generate-voiceover/
├── generate-captions/
├── assemble-video/
└── export-video/
```

### Database Schema
```sql
-- Projects
CREATE TABLE projects (
  id UUID PRIMARY KEY,
  user_id UUID,
  prompt TEXT,
  tone TEXT,
  language TEXT,
  voice_type TEXT,
  duration INTEGER,
  status TEXT,
  created_at TIMESTAMP
);

-- Videos
CREATE TABLE videos (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  script TEXT,
  video_url TEXT,
  thumbnail_url TEXT,
  status TEXT,
  created_at TIMESTAMP
);

-- Scenes
CREATE TABLE scenes (
  id UUID PRIMARY KEY,
  video_id UUID REFERENCES videos(id),
  scene_number INTEGER,
  description TEXT,
  duration INTEGER,
  image_url TEXT,
  video_url TEXT
);

-- Assets
CREATE TABLE assets (
  id UUID PRIMARY KEY,
  video_id UUID REFERENCES videos(id),
  type TEXT,
  url TEXT,
  metadata JSONB
);
```

## MVP Scope

### ✅ Included
- Text prompt input
- Script generation with LLM
- Scene breakdown (3-5 scenes)
- Image generation per scene
- Voiceover generation (TTS)
- Caption generation (STT)
- Basic video assembly
- Download links
- 9:16 vertical format support

### ❌ Not in MVP (Future)
- Full video editing with FFmpeg
- Background music integration
- Advanced transitions
- Face/voice cloning
- Batch generation
- Trend detection AI
- Monetization features
- Multi-format export (only 9:16)

## Success Criteria

1. User can enter a text prompt
2. System generates a complete script
3. System creates visual assets for each scene
4. System generates AI voiceover
5. System provides downloadable video assets
6. Process completes in < 5 minutes
7. Output is 9:16 vertical format

## Timeline Estimate

- Phase 1: Database & UI - 30 actions
- Phase 2: Script Generation - 20 actions
- Phase 3: Asset Generation - 30 actions
- Phase 4: Video Assembly - 20 actions
- Phase 5: Polish - 20 actions

**Total: ~120 actions** (Complex project)

## Next Steps

1. Create database schema
2. Build video generation form UI
3. Implement script generation Edge Function
4. Implement scene breakdown logic
5. Implement asset generation
6. Implement basic video assembly
7. Add preview and export

Let's start building! 🚀
