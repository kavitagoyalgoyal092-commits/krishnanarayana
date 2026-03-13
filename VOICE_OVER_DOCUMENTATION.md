# Voice-Over (Text-to-Speech) Feature Documentation

## Overview

The Voice-Over feature adds natural speech capability to the ChatGPT app, allowing AI responses to be read aloud with clear pronunciation, appropriate intonation, and emotional expression. This enhances accessibility and creates a more engaging conversational experience.

---

## Features

### 1. Natural Speech
- Clear, natural voice synthesis
- Proper pronunciation of words
- Smooth and consistent pace
- Human-like intonation

### 2. Emotion and Tone
- Context-aware emotional expression
- Adjustable tone based on content
- Expressive delivery for engaging conversations

### 3. Voice Selection
- Multiple voice options available
- Default: "Heart" voice
- Additional voices: Alloy, Echo, Fable, Onyx, Nova, Shimmer

### 4. Playback Controls
- Play/Stop button
- Pause/Resume functionality
- Visual feedback during playback
- Loading indicator

### 5. Automatic Integration
- Appears on all AI responses
- Hidden during message streaming
- Only visible for completed messages
- Seamless UI integration

---

## How to Use

### Basic Usage

1. **Find the Speaker Icon**
   - Look for the 🔊 (Volume2) icon below AI responses
   - Icon appears after the message is fully loaded
   - Located near the message reactions

2. **Play Audio**
   - Click the speaker icon
   - Audio generation begins (loading spinner appears)
   - Playback starts automatically when ready
   - Icon changes to 🔇 (VolumeX) during playback

3. **Stop Audio**
   - Click the speaker icon again while playing
   - Audio stops immediately
   - Ready to play again

4. **Pause/Resume**
   - Pause button (⏸️) appears during playback
   - Click to pause audio
   - Click play button (▶️) to resume
   - Maintains position in audio

### Advanced Usage

#### Voice Selection

In the Features Demo page:
1. Navigate to Features Demo (click "✨ Features")
2. Scroll to "Voice-Over Demo" section
3. Use the voice selector dropdown
4. Choose from 7 different voices
5. Click speaker icon to hear the selected voice

#### Available Voices

| Voice | Description | Best For |
|-------|-------------|----------|
| Heart | Default, warm and friendly | General conversation |
| Alloy | Neutral and clear | Professional content |
| Echo | Deep and resonant | Storytelling |
| Fable | Expressive and dynamic | Creative content |
| Onyx | Strong and authoritative | Formal content |
| Nova | Bright and energetic | Upbeat messages |
| Shimmer | Soft and gentle | Calm explanations |

---

## Technical Details

### Architecture

#### Edge Function
- **Name**: `text-to-speech`
- **Location**: `/supabase/functions/text-to-speech/index.ts`
- **API**: Text-to-Speech API (Plugin ID: 622d8cd1-cfa2-45b4-8440-f9e4125c46da)
- **Endpoint**: `POST /v1/audio/speech`

#### Frontend Component
- **Name**: `TextToSpeech`
- **Location**: `/src/components/chat/TextToSpeech.tsx`
- **Props**:
  - `text` (string, required): Text to convert to speech
  - `autoPlay` (boolean, optional): Auto-play on mount
  - `showVoiceSelector` (boolean, optional): Show voice dropdown
  - `size` ('sm' | 'md' | 'lg', optional): Button size

#### Integration
- **Component**: `MessageBubble`
- **Location**: `/src/components/chat/MessageBubble.tsx`
- **Condition**: Only shown for AI responses (not user messages)
- **Visibility**: Hidden during streaming, shown when complete

### API Request Format

```typescript
{
  text: string,      // Text content to convert
  voice: string,     // Voice type (default: 'heart')
  format: string     // Audio format (default: 'mp3')
}
```

### API Response

- **Type**: Binary audio file (ArrayBuffer)
- **Format**: MP3 (audio/mpeg)
- **Content-Type**: application/octet-stream

### Audio Playback

```typescript
// Create blob from response
const blob = new Blob([data], { type: 'audio/mpeg' });
const audioUrl = URL.createObjectURL(blob);

// Create and play audio
const audio = new Audio(audioUrl);
await audio.play();

// Cleanup
URL.revokeObjectURL(audioUrl);
```

---

## User Experience

### Visual Feedback

1. **Idle State**
   - 🔊 Speaker icon (Volume2)
   - Gray color
   - Hover effect

2. **Loading State**
   - ⏳ Loading spinner
   - Animated rotation
   - Button disabled

3. **Playing State**
   - 🔇 Muted speaker icon (VolumeX)
   - Indicates audio is playing
   - Pause button appears

4. **Paused State**
   - ▶️ Play button
   - Resume playback
   - Maintains audio position

### Error Handling

#### No Text Error
```
Title: "No Text"
Description: "There is no text to read aloud."
```

#### Generation Error
```
Title: "Speech Generation Failed"
Description: "Failed to generate speech. Please try again."
```

#### Playback Error
```
Title: "Playback Error"
Description: "Failed to play audio."
```

---

## Integration Points

### 1. MessageBubble Component

```tsx
{/* Text-to-Speech - Only for AI responses */}
{!isUser && !isStreaming && message.content && (
  <div className="mt-2">
    <TextToSpeech text={message.content} size="sm" />
  </div>
)}
```

### 2. Features Demo Page

```tsx
<TextToSpeech 
  text="Demo text here..."
  showVoiceSelector={true}
  size="md"
/>
```

### 3. Custom Implementation

```tsx
import { TextToSpeech } from '@/components/chat/TextToSpeech';

<TextToSpeech 
  text="Your text here"
  autoPlay={false}
  showVoiceSelector={false}
  size="sm"
/>
```

---

## Performance Considerations

### Audio Generation
- **First Request**: 2-5 seconds (API processing)
- **Subsequent Requests**: 1-3 seconds (cached)
- **Network**: Depends on connection speed

### Memory Management
- Audio URLs are revoked after playback
- Only one audio instance per component
- Automatic cleanup on unmount

### Best Practices
1. Don't auto-play multiple messages simultaneously
2. Stop previous audio before starting new one
3. Clean up audio resources properly
4. Handle errors gracefully

---

## Accessibility

### Benefits
- **Visual Impairment**: Audio alternative to text
- **Reading Difficulties**: Easier content consumption
- **Multitasking**: Listen while doing other tasks
- **Language Learning**: Hear correct pronunciation

### Keyboard Support
- Tab to focus speaker button
- Enter/Space to activate
- Escape to stop (if focused)

### Screen Reader Support
- Proper ARIA labels
- Button titles for context
- State announcements

---

## Use Cases

### 1. Learning and Education
- Hear explanations read aloud
- Practice pronunciation
- Study while multitasking
- Accessibility for students

### 2. Accessibility
- Visual impairment support
- Reading difficulties assistance
- Dyslexia-friendly option
- Hands-free operation

### 3. Multitasking
- Listen while working
- Hear responses while cooking
- Audio during commute
- Background listening

### 4. Language Learning
- Hear correct pronunciation
- Practice listening skills
- Learn intonation patterns
- Improve comprehension

### 5. Content Consumption
- Long-form content
- Technical explanations
- Story narration
- News and updates

---

## Limitations

### Current Limitations
1. **Language**: Optimized for English (supports 100+ languages)
2. **Internet Required**: API call needed for each generation
3. **No Offline Mode**: Requires active connection
4. **Single Voice per Message**: Can't change voice mid-playback
5. **No Speed Control**: Fixed playback speed

### Future Enhancements
- Playback speed control (0.5x, 1x, 1.5x, 2x)
- Pitch adjustment
- Volume control
- Download audio file
- Offline caching
- Custom voice training
- Multi-language auto-detection
- Background playback
- Queue management
- Playlist creation

---

## Troubleshooting

### Audio Not Playing

**Problem**: Click speaker icon but no audio plays

**Solutions**:
1. Check internet connection
2. Verify browser audio permissions
3. Check system volume
4. Try different browser
5. Refresh the page

### Loading Takes Too Long

**Problem**: Spinner shows for extended time

**Solutions**:
1. Check network speed
2. Try shorter text
3. Wait for API response (up to 30 seconds)
4. Refresh and try again

### Voice Sounds Robotic

**Problem**: Audio lacks natural intonation

**Solutions**:
1. Try different voice option
2. Check text formatting
3. Ensure proper punctuation
4. Use shorter sentences

### Playback Stops Unexpectedly

**Problem**: Audio stops mid-playback

**Solutions**:
1. Check browser console for errors
2. Verify audio file loaded completely
3. Check for browser tab throttling
4. Ensure stable internet connection

---

## API Configuration

### Environment Variables

```bash
# Automatically injected by Supabase
INTEGRATIONS_API_KEY=<your-api-key>
```

### Edge Function Deployment

```bash
# Deploy the function
supabase functions deploy text-to-speech

# Test the function
curl -X POST https://your-project.supabase.co/functions/v1/text-to-speech \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello world", "voice": "heart", "format": "mp3"}'
```

---

## Security

### API Key Protection
- API key stored in Edge Function environment
- Never exposed to client-side code
- Secure server-to-server communication

### Content Validation
- Text length limits enforced
- Input sanitization
- Error handling for malicious input

### Rate Limiting
- API rate limits apply
- Client-side throttling recommended
- Prevent abuse and excessive usage

---

## Browser Compatibility

### Fully Supported
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Mobile Support
- ✅ Mobile Chrome
- ✅ Mobile Safari
- ✅ Mobile Firefox

### Required APIs
- Web Audio API
- Fetch API
- Blob API
- URL.createObjectURL

---

## Testing

### Manual Testing

1. **Basic Playback**
   - Click speaker icon
   - Verify audio plays
   - Check audio quality

2. **Stop Functionality**
   - Start playback
   - Click stop
   - Verify audio stops

3. **Pause/Resume**
   - Start playback
   - Click pause
   - Click resume
   - Verify position maintained

4. **Voice Selection**
   - Go to Features Demo
   - Select different voice
   - Play audio
   - Verify voice changed

5. **Error Handling**
   - Disconnect internet
   - Try to play
   - Verify error message

### Automated Testing

```typescript
// Component test
import { render, fireEvent, waitFor } from '@testing-library/react';
import { TextToSpeech } from './TextToSpeech';

test('plays audio when speaker icon clicked', async () => {
  const { getByTitle } = render(<TextToSpeech text="Test" />);
  const button = getByTitle('Read aloud');
  
  fireEvent.click(button);
  
  await waitFor(() => {
    expect(button).toHaveAttribute('title', 'Stop reading');
  });
});
```

---

## Summary

The Voice-Over feature transforms the ChatGPT app into a truly multimodal experience by adding natural speech synthesis. With support for multiple voices, intuitive controls, and seamless integration, users can now listen to AI responses with clear, expressive audio. This enhances accessibility, enables multitasking, and creates a more engaging conversational experience.

### Key Benefits
- ✅ Natural, expressive speech
- ✅ Multiple voice options
- ✅ Easy-to-use controls
- ✅ Seamless integration
- ✅ Accessibility support
- ✅ Error handling
- ✅ Mobile compatible

### Quick Stats
- **Voices Available**: 7
- **Audio Format**: MP3
- **Generation Time**: 2-5 seconds
- **Browser Support**: All modern browsers
- **Mobile Support**: Full support

---

**Version**: 1.0.0  
**Status**: 🟢 Active  
**Last Updated**: 2026-02-01  
**Feature Count**: 11 Advanced Features
