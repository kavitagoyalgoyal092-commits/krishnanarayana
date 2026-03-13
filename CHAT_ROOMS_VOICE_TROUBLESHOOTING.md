# Chat Rooms & Voice System - Troubleshooting Guide

## ✅ System Status Check

### Database Tables
- ✅ `chat_rooms` table exists
- ✅ `room_members` table exists
- ✅ `chat_messages` table exists
- ✅ RLS policies configured

### Edge Functions
- ✅ `transcribe-audio` function deployed
- ✅ Speech-to-Text API integration configured

### Routes
- ✅ `/chat-rooms` - Chat rooms list page
- ✅ `/chat-rooms/:roomId` - Individual chat room page
- ✅ Both routes protected with AuthGuard

### Components
- ✅ ChatRoomsPage - Room listing and creation
- ✅ GroupChatRoomPage - Individual room chat interface
- ✅ VoiceRecorder - Voice input component
- ✅ Chat Rooms button visible in header

---

## 🔍 Common Issues & Solutions

### Issue 1: Chat Room Creation Not Working

#### Possible Causes:
1. **User not authenticated**
   - Solution: Make sure you're logged in at `/auth`
   
2. **User profile not created**
   - Solution: The system auto-creates profiles, but check:
   ```sql
   SELECT * FROM user_profiles WHERE user_id = auth.uid();
   ```

3. **RLS policies blocking creation**
   - Solution: Check if policies allow INSERT for authenticated users

#### How to Test:
1. Navigate to `/auth` and login
2. Click "Chat Rooms" button in header
3. Click "Create New Room" button
4. Fill in room name and description
5. Click "Create Room"
6. Should see success message and room appears in list

#### Debug Steps:
```javascript
// Open browser console and check for errors
// Look for:
// - "Error creating room"
// - "Profile Not Found"
// - "Failed to create user profile"
```

---

### Issue 2: Voice System Not Working

#### Possible Causes:
1. **Microphone permissions not granted**
   - Solution: Browser will prompt for mic access, click "Allow"
   
2. **Edge Function not deployed**
   - Solution: Already deployed! ✅
   
3. **INTEGRATIONS_API_KEY not set**
   - Solution: Check Supabase Edge Function secrets

#### How to Test:
1. Open any chat interface
2. Click the microphone icon
3. Grant microphone permissions when prompted
4. Click the red record button
5. Speak clearly for 3-5 seconds
6. Click stop button
7. Wait for transcription (should see "Transcribing audio...")
8. Transcribed text should appear in input box

#### Debug Steps:
```javascript
// Check browser console for:
// - "Error starting recording"
// - "Transcription failed"
// - "Failed to access microphone"

// Check microphone permissions:
navigator.permissions.query({ name: 'microphone' })
  .then(result => console.log('Mic permission:', result.state));
```

---

### Issue 3: Chat Rooms Not Loading

#### Possible Causes:
1. **No rooms created yet**
   - Solution: Create your first room!
   
2. **User not member of any rooms**
   - Solution: Join a room using invite code
   
3. **Database query error**
   - Solution: Check browser console for errors

#### How to Test:
1. Navigate to `/chat-rooms`
2. Should see either:
   - List of rooms you're a member of
   - Empty state with "Create New Room" button

#### Debug Steps:
```javascript
// Check if rooms are being fetched:
// Open browser console and look for:
// - "Error fetching rooms"
// - Network requests to Supabase
```

---

## 🧪 Complete Testing Checklist

### Authentication Flow
- [ ] Navigate to `/auth`
- [ ] Sign up with email/password
- [ ] Verify email (if required)
- [ ] Login successfully
- [ ] User profile auto-created

### Chat Room Creation
- [ ] Click "Chat Rooms" button in header
- [ ] Click "Create New Room"
- [ ] Enter room name: "Test Room"
- [ ] Enter description: "Testing chat rooms"
- [ ] Click "Create Room"
- [ ] Room appears in list
- [ ] Invite code generated
- [ ] Can click on room to open

### Chat Room Messaging
- [ ] Open a chat room
- [ ] Type a message
- [ ] Send message
- [ ] Message appears in chat
- [ ] Real-time updates work
- [ ] Can see other members' messages

### Voice Input
- [ ] Click microphone icon
- [ ] Grant microphone permission
- [ ] Click record button
- [ ] Speak: "Hello, this is a test"
- [ ] Click stop button
- [ ] Wait for transcription
- [ ] Text appears in input box
- [ ] Can send transcribed message

### AI Integration in Chat Rooms
- [ ] In a chat room, type: "@AI what is 2+2?"
- [ ] Send message
- [ ] AI should respond
- [ ] Response appears in chat

---

## 🔧 Manual Fixes

### Fix 1: Reset User Profile
If profile creation fails, manually create it:

```sql
-- Run in Supabase SQL Editor
INSERT INTO user_profiles (user_id, full_name, whatsapp_verified)
VALUES (
  auth.uid(),
  'Your Name',
  false
);
```

### Fix 2: Check RLS Policies
Verify policies allow room creation:

```sql
-- Check if you can insert into chat_rooms
SELECT * FROM chat_rooms LIMIT 1;

-- If error, check policies:
SELECT * FROM pg_policies WHERE tablename = 'chat_rooms';
```

### Fix 3: Test Edge Function Directly
Test transcribe-audio function:

```bash
# Using curl (replace with your Supabase URL and key)
curl -X POST \
  'https://YOUR_PROJECT.supabase.co/functions/v1/transcribe-audio' \
  -H 'Authorization: Bearer YOUR_ANON_KEY' \
  -F 'file=@test-audio.webm' \
  -F 'response_format=json'
```

---

## 📊 Expected Behavior

### Chat Rooms Page
- Shows list of rooms you're a member of
- "Create New Room" button visible
- "Join Room" button visible
- Each room shows:
  - Room name
  - Member count
  - Last activity time
  - Click to open

### Individual Chat Room
- Shows room name in header
- Shows member list (optional sidebar)
- Message input at bottom
- Messages display in chronological order
- Real-time updates
- Voice input button available
- Can mention @AI for AI responses

### Voice Input
- Microphone icon in chat input
- Click opens voice recorder dialog
- Red record button
- Recording indicator (pulsing animation)
- Stop button
- Processing indicator
- Transcribed text appears in input

---

## 🚨 Known Limitations

1. **Voice Input**
   - Requires HTTPS or localhost
   - Requires microphone permissions
   - Audio format: WebM
   - Max recording length: ~60 seconds recommended

2. **Chat Rooms**
   - Requires authentication
   - User must have profile
   - Real-time updates require active connection

3. **AI Responses**
   - Must mention @AI in message
   - Response time: 2-10 seconds
   - Requires active internet connection

---

## 📞 Support

If issues persist after following this guide:

1. **Check Browser Console**
   - Press F12
   - Go to Console tab
   - Look for red error messages
   - Copy error text

2. **Check Network Tab**
   - Press F12
   - Go to Network tab
   - Look for failed requests (red)
   - Check response details

3. **Check Supabase Logs**
   - Go to Supabase Dashboard
   - Edge Functions → Logs
   - Look for errors in transcribe-audio function

4. **Verify Environment**
   - Browser: Chrome/Edge/Firefox (latest)
   - Internet: Stable connection
   - Microphone: Working and connected
   - Permissions: Granted for microphone

---

## ✅ Quick Test Script

Run this in browser console to test everything:

```javascript
// Test 1: Check authentication
const checkAuth = async () => {
  const { data: { user } } = await supabase.auth.getUser();
  console.log('User:', user ? '✅ Logged in' : '❌ Not logged in');
};

// Test 2: Check profile
const checkProfile = async () => {
  const { data } = await supabase
    .from('user_profiles')
    .select('*')
    .single();
  console.log('Profile:', data ? '✅ Exists' : '❌ Missing');
};

// Test 3: Check rooms
const checkRooms = async () => {
  const { data } = await supabase
    .from('chat_rooms')
    .select('*');
  console.log('Rooms:', data?.length || 0, 'found');
};

// Test 4: Check microphone
const checkMic = async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    console.log('Microphone: ✅ Working');
    stream.getTracks().forEach(track => track.stop());
  } catch (error) {
    console.log('Microphone: ❌ Not accessible');
  }
};

// Run all tests
(async () => {
  await checkAuth();
  await checkProfile();
  await checkRooms();
  await checkMic();
})();
```

---

**Last Updated**: 2026-03-01  
**Status**: All systems operational ✅
