# Badminton Community: Planning Document

- Date: 2026-11-27
- Status: draft v0.2 (planning only, no code yet)
- Project folder (proposed): `projects/badminton-community/`
- Reference analysis: [references.md](./references.md)

### Change log

| Version | Date | Changes |
|---|---|---|
| v0.1 | 2026-11-27 | First draft |
| v0.2 | 2026-11-27 | Detailed comments and likes, added bookmarks (save) and profile view (popover + public profile page), updated IA, screens, flows, data model, scope and open questions |

---

## 1. Overview

| Item | Content |
|---|---|
| Working name | **셔틀톡 (ShuttleTalk)**, tentative. To be confirmed by the user. |
| One-line definition | A badminton community where members log in to share posts about clubs, partners, games and gear. |
| Purpose | Log in, then write, read, react to, save and talk about badminton posts. |
| Platform | Responsive web (mobile first, desktop supported) |
| Tone | Sporty & Clean: energetic blue, clean white, easy to post |

### Problems to solve
- Club and guest recruiting is scattered across group chats and is hard to search.
- It is hard to find a partner of a similar level in my area.
- Gear reviews and lesson tips are hard to find in one place.
- Before joining a game, it is hard to know who the other person is (level, region, activity).

## 2. Target users

| Persona | Needs |
|---|---|
| Beginner (구력 1년 미만) | Lesson tips, gear advice, a beginner-friendly club, saving useful posts |
| Club member / A–D grade player | Guest games, partners for tournaments, game talk, checking a partner's profile |
| Club operator | Club promotion, member and guest recruiting, answering questions in comments |

## 3. Core features (MVP)

### 3.1 Account
- Sign up / log in with email + password.
- Social login: Kakao and Google (Kakao first, as in Kokmoongchi).
- Profile: nickname, region (시/구), grade (초심, D, C, B, A, 자강), club (optional), short bio (optional, up to 100 chars), profile image.
- Log out, password reset by email.
- Non-members can **read** the list, posts, comments and public profiles. Writing, comments, likes and bookmarks require login.

### 3.2 Posts
- Create, read, update, delete (only the author can edit and delete).
- Fields: category, title, content, images (up to 5), region (optional).
- Recruit-type categories add: date and time, place, level, number of people, status (모집 중 / 마감).
- View count, like count, comment count.

### 3.3 Categories (board types)

| Category | Description | Extra fields |
|---|---|---|
| 자유게시판 | Free talk | none |
| 클럽 홍보·모집 | Club promotion, member recruiting | region, level, schedule |
| 게스트·파트너 모집 | Guest games, tournament partners | date, place, level, people, status |
| 대회·일정 | Tournament and event info | date range, status badge |
| 장비 리뷰 | Rackets, strings, shoes, shuttles | product name, rating (1–5) |
| 레슨·팁 | Technique, rules, training | none |

### 3.4 Comments
- Write a comment on a post (login required, 1–500 chars).
- Replies: one level only (reply to a comment). A reply to a reply is attached to the same parent with an "@nickname" mention text.
- Edit and delete own comments. Edited comments show "(수정됨)".
- Deleted comment that has replies: the row stays with "삭제된 댓글입니다." so the thread is kept. Without replies, it is removed from the list.
- Post author's comments show an "작성자" badge.
- Comment likes (see 3.5).
- Order: oldest first, replies under their parent.
- Report a comment (reason: spam, abuse, other).
- Guests see the comment list, but the input is replaced by a "로그인하고 댓글 남기기" prompt.
- The post's `comment_count` is updated when comments are added or deleted.

### 3.5 Likes
- Like a **post** and like a **comment**. Toggle on and off, one per user.
- Heart icon + count. Filled heart and primary color when liked.
- Optimistic update: the UI changes immediately, and rolls back with an error toast if the request fails.
- A guest who taps like is asked to log in (dialog with a "로그인" button and return path).
- Users cannot like their own post (button disabled, tooltip "내 글에는 좋아요를 누를 수 없어요"). **To be decided.**
- "좋아요한 글" list on my page.
- The popular sort uses like count (with comments and views as secondary signals).

### 3.6 Bookmarks (save)
- Save a post to read later. Toggle with a bookmark icon on the post detail page and on list rows.
- Private: only the owner can see what they saved. No count is shown to others.
- Toast on save: "저장했어요. 마이페이지에서 볼 수 있어요." with a link to the saved tab.
- "저장한 글" tab on my page, newest saved first. Each row shows the post's category, title, author and saved date.
- If a saved post is deleted or hidden, it shows as "삭제된 글입니다." in the saved list and can be removed from the list.
- Saved recruit posts show the current status (모집 중 / 마감), so users can see when a game is full.
- Simple list in the MVP. Folders and notes come later.

### 3.7 Profile view
- **Profile popover**: tap or hover a nickname or avatar (in post lists, post detail and comments) to open a small card:
  - avatar, nickname, grade badge, region, club
  - activity numbers: posts, comments, likes received
  - "프로필 보기" button → profile page
  - Keyboard accessible (focus + Enter), closes with Esc or an outside click. On mobile it opens as a bottom sheet.
- **Public profile page** (`/users/:nickname`):
  - Header: avatar, nickname, grade, region, club, bio, join date
  - Activity summary: posts, comments, likes received
  - Tab "작성한 글": the user's posts (with category chips and load more)
  - On my own profile, an "프로필 수정" button appears and links to my page.
- **Public vs private**

| Item | Public profile | Only me |
|---|---|---|
| Nickname, avatar, grade, region, club, bio, join date | ✓ | ✓ |
| Activity numbers (posts, comments, likes received) | ✓ | ✓ |
| Posts written | ✓ | ✓ |
| Comments written | ✗ | ✓ |
| Liked posts | ✗ | ✓ |
| Saved posts | ✗ | ✓ |
| Email, login method | ✗ | ✓ (settings) |

- A blocked or deleted account shows "탈퇴했거나 찾을 수 없는 회원입니다."

### 3.8 Discovery
- Category chips, search (title, content, region), sort (latest, popular).
- "더 보기" load-more pagination (20 posts per page).

### 3.9 My page
- Profile card + edit (avatar, nickname, region, grade, club, bio).
- Tabs: 내가 쓴 글 · 내 댓글 · 좋아요한 글 · 저장한 글.
- "내 프로필 미리보기" link to my public profile.

### 3.10 Safety (from the spam observed on Kokmoongchi)
- Report button on every post and comment, auto-hide after N reports (N = 3, tentative).
- Posting and commenting limits for new accounts (e.g. 5 posts and 30 comments per day).
- Block links to external messengers in the first version? (to be decided)
- Admin role: hide or delete posts and comments, block users.

## 4. Information architecture

```
/                     Home (hero, popular posts, recruiting now, upcoming events)
/login                Login
/signup               Sign up (+ profile setup after social login)
/board                All posts (category chips, search, sort)
/board?category=xxx   Category filter
/posts/:id            Post detail (content, like, save, share, report, comments)
/posts/new            Write (login required)
/posts/:id/edit       Edit (author only)
/users/:nickname      Public profile (info, activity, posts)
/me                   My page (login required)
/me?tab=posts         My posts (default tab)
/me?tab=comments      My comments
/me?tab=likes         Liked posts
/me?tab=saved         Saved posts
*                     404
```

Global header: logo · 게시판 · 모집 · 대회·일정 · 장비 리뷰 · (search icon) · 로그인 or profile menu (내 프로필, 저장한 글, 마이페이지, 로그아웃).

## 5. Screen plan (wireframe notes)

### 5.1 Home
- Hero: English eyebrow ("SHUTTLE TALK COMMUNITY") + 2-line bold title with a rotating keyword, e.g. "함께 칠 [클럽 / 파트너 / 게스트]를 찾는 곳" (Toss Place). Social-proof numbers: members, posts today.
- Primary pill CTA "글쓰기" + tinted secondary "둘러보기" (Toss Place).
- Sections: 지금 모집 중 (recruit cards with status badge), 인기 글 (by likes), 다가오는 대회·일정 (BWF-style date cards).

### 5.2 Board list (Kokmoongchi community pattern)
- Hero title + description, big circular "글쓰기" button (desktop).
- Category chips (active = navy fill), search bar, sort select.
- List card with rows: category badge · title · 1-line excerpt · avatar + nickname (opens profile popover) · region · relative time · like / view / comment counts · bookmark icon.
- Recruit rows also show a status badge (모집 중 / 마감) and date.
- Mobile: fixed bottom "글쓰기" button (Medi-Lab bottom bar idea).
- Empty state: copy written in the user's voice (Medi-Lab), e.g. "아직 글이 없어요. 첫 번째 랠리를 시작해 보세요."

### 5.3 Post detail
- Breadcrumb (category), title.
- Author block: avatar, nickname, grade badge, region, time. Tapping the avatar or nickname opens the profile popover.
- Content and images, recruit info box (date, place, level, people, status).
- **Action bar** (below the content, sticky at the bottom on mobile):

```
[♥ 좋아요 12]  [🔖 저장]  [🔗 공유]                [⚑ 신고]
```

- Author menu (⋯): edit, delete (confirm dialog), change recruit status.
- **Comment area**:

```
댓글 8
┌──────────────────────────────────────────────┐
│ (avatar) 드롭샷 · C조 · 송파구   [작성자]   3분 전 │
│ 토요일 10시 게스트 2명 더 가능해요!               │
│ ♥ 3   답글                              ⋯    │
│    └ (avatar) 셔틀러 · D조 · 2분 전             │
│      @드롭샷 저 참여할게요!                     │
│      ♥ 1   답글                         ⋯    │
│ 삭제된 댓글입니다.                               │
└──────────────────────────────────────────────┘
[ 댓글을 입력하세요                    ] [등록]
```

  - Guests: the input is replaced by "로그인하고 댓글 남기기" button.
  - ⋯ menu: edit, delete (own comments) / report (others).

### 5.4 Write / edit
- Category select → extra fields appear for recruit / review types.
- Title, content (plain textarea in MVP), image upload with preview.
- Validation: title 2–60 chars, content 10+ chars, required recruit fields.
- Leave-page warning when there are unsaved changes.

### 5.5 Login / sign up (Milk T + Kokmoongchi)
- One centered card on a light tinted background.
- Social buttons first: 카카오로 시작하기 (`#FEE500`), Google로 계속하기 (white with border).
- Divider "또는", then email and password inputs, "로그인 상태 유지" checkbox with a note: use it only on a personal device (Milk T).
- Links: 회원가입, 비밀번호 찾기, 이용약관, 개인정보처리방침.
- Optional illustration: a shuttlecock character next to the card (Milk T mascot idea). To be decided.
- After the first social login: profile setup (nickname, region, grade, optional bio) + terms agreement.
- Login prompt dialog (used for like, save and comment by guests): short message + "로그인" + "취소", and returns to the same post after login.

### 5.6 Profile popover

```
┌────────────────────────────┐
│ (avatar)  드롭샷   [C조]     │
│ 서울 송파구 · 셔틀온 송파       │
│ 글 24 · 댓글 130 · 받은 ♥ 210 │
│ [ 프로필 보기 → ]             │
└────────────────────────────┘
```

- Desktop: popover near the nickname. Mobile: bottom sheet.

### 5.7 Public profile page

```
┌──────────────────────────────────────────────┐
│ (large avatar)  드롭샷  [C조]                    │
│ 서울 송파구 · 셔틀온 송파 · 2026.03 가입             │
│ "주말 아침 복식 좋아해요. 드롭 연습 중!"              │
│ 글 24   댓글 130   받은 좋아요 210                 │
│                          [프로필 수정] (me only) │
├──────────────────────────────────────────────┤
│ 작성한 글                                       │
│ [전체] [모집] [자유] [장비 리뷰] ...               │
│ - post row (same style as the board list)       │
│ [더 보기]                                       │
└──────────────────────────────────────────────┘
```

### 5.8 My page
- Profile card (avatar, nickname, grade, region, club, bio) + edit + "내 프로필 미리보기".
- Tabs: 내가 쓴 글 · 내 댓글 · 좋아요한 글 · 저장한 글.
  - 내 댓글: comment text + the post title it belongs to (link).
  - 좋아요한 글 / 저장한 글: post rows. Saved rows have a bookmark toggle to remove them.
- Empty states per tab, e.g. "아직 저장한 글이 없어요. 마음에 드는 글을 🔖로 저장해 보세요."

## 6. User flows

**Write a post**
1. Visitor opens the board → taps "글쓰기".
2. Not logged in → redirect to `/login` (keep the return path).
3. Logs in (social or email). First-time social user → profile setup → agree to terms.
4. Returns to `/posts/new` → chooses category → fills in fields → submits.
5. Moves to the new post's detail page, with a success toast.

**Comment and reply**
1. Logged-in user opens a post → writes a comment → "등록".
2. The comment appears at the bottom of the list and the count goes up.
3. Another user taps "답글" → the reply input opens under that comment with "@nickname" → submits.

**Like**
1. User taps ♥ on a post or comment → the heart fills and the count goes up at once.
2. Taps again → like is removed. If the request fails, the UI rolls back with a toast.
3. Guest taps ♥ → login prompt dialog → after login, returns to the post.

**Save and read later**
1. User finds a useful lesson tip or a recruit post → taps 🔖 → toast "저장했어요".
2. Later: profile menu → "저장한 글" (or `/me?tab=saved`) → opens the post.
3. Recruit post shows "마감" if it is closed → user removes it from the list.

**Check a partner's profile before joining a game**
1. Board → "게스트·파트너 모집" → opens a "모집 중" post.
2. Taps the author's nickname → profile popover (grade, region, club, activity).
3. Taps "프로필 보기" → checks the author's other posts.
4. Leaves a comment to join. The author changes the status to "마감" when full.

## 7. Design direction (draft)

| Token | Draft | Source |
|---|---|---|
| Primary | Sporty blue `#0B50CC` (alt: `#3182F6`) | Kokmoongchi / Toss Place |
| Primary soft | `#E8F0FF` | Kokmoongchi, Toss Place `#E8F3FF` |
| Navy (strong UI) | `#071E3D` | Kokmoongchi |
| Text | `#1A1A1C` / sub `#65758B` | Medi-Lab / Kokmoongchi |
| Surface | `#FFFFFF`, `#F5F9FF`, `#F2F4F6` | Medi-Lab, Toss Place |
| Border | `#E2EBF0` | Kokmoongchi |
| Accent (recruiting) | Shuttle green or lime, **to be decided** | none (needs user decision) |
| Like (active) | Primary blue or a red heart, **to be decided** | none (needs user decision) |
| Font | Pretendard | Medi-Lab |
| Headings | Bold 700–800, 2-line, English eyebrow | Medi-Lab, Kokmoongchi |
| Radius | buttons pill, chips 10px, cards 16–18px, inputs 8px, popover 12px | Toss Place, Kokmoongchi |
| Motion | 0.2–0.3s ease-in-out hover, rotating hero keyword, light scroll reveal, small "pop" scale on like/save | Medi-Lab, Toss Place |

The design system will be defined in the project's `src/theme.js` after this plan is approved (design-system rule).

## 8. Data model (draft)

```
profiles       id (= auth user id), nickname (unique), region, grade, club, bio, avatar_url,
               role (user/admin), is_blocked, created_at
posts          id, author_id → profiles, category, title, content, region, images (text[]),
               recruit_date, recruit_place, recruit_level, recruit_people, recruit_status,
               rating, view_count, like_count, comment_count, is_hidden, created_at, updated_at
comments       id, post_id → posts, author_id → profiles, parent_id → comments (nullable),
               content, like_count, is_deleted, is_hidden, created_at, updated_at
post_likes     user_id, post_id (primary key: user_id + post_id), created_at
comment_likes  user_id, comment_id (primary key: user_id + comment_id), created_at
bookmarks      user_id, post_id (primary key: user_id + post_id), created_at
reports        id, reporter_id, target_type (post/comment), target_id, reason, created_at
```

Profile activity numbers (posts, comments, likes received) come from a view or a database function, e.g. `profile_stats(nickname)`.

Counters (`like_count`, `comment_count`) are kept in sync with database triggers so lists do not need extra queries.

Access rules (Row Level Security):
- Anyone can read posts and comments that are not hidden, and public profile fields.
- Only logged-in users can insert. Only the author can update or delete their own posts and comments.
- `post_likes`, `comment_likes`: a user can insert and delete only their own rows. Counts are public.
- `bookmarks`: a user can **read**, insert and delete only their own rows (private).
- Admins can update `is_hidden` and `is_blocked`, and delete.

## 9. Tech stack (proposal)

| Area | Choice | Note |
|---|---|---|
| Front end | React 19 + Vite, JavaScript | Same as the existing repository rules |
| UI | MUI 9 + Emotion, shared `theme.js` | Popover, Drawer (bottom sheet), Tabs, Snackbar for toasts |
| Routing | React Router 7 | `basename` for GitHub Pages |
| Back end | **Supabase** (Auth, Postgres, Storage, RLS) | Supabase MCP is already connected |
| Auth | Email + Kakao + Google OAuth | Kakao needs a Kakao Developers app |
| Images | Supabase Storage buckets `post-images`, `avatars` | size limit, e.g. 5MB per image |
| Deploy | GitHub Pages via GitHub Actions | Deployment rule |

## 10. Scope

### MVP (first version)
- Email + social login, profile setup (with bio)
- Post CRUD with 6 categories and recruit fields
- Comments with one level of replies, edit, delete, author badge
- Likes on posts and comments
- Bookmarks (save) and the saved tab
- Profile popover and public profile page
- View count, report
- Category chips, search, sort, load more
- My page with 4 tabs
- Responsive layout

### Later
- Follow users and a "following" feed
- Notifications (comments and replies on my post, likes, recruit status of saved posts)
- Bookmark folders and notes
- Profile privacy settings (hide region or club)
- Real-time chat or DMs between members
- Club pages (members, schedule, attendance), as in Kokmoongchi
- Rich text editor, image editing
- Map-based court search
- Admin dashboard

## 11. Open questions for the user

1. Service name: keep "셔틀톡 (ShuttleTalk)" or another name?
2. Primary blue: Kokmoongchi-style deep blue `#0B50CC` or Toss-style bright blue `#3182F6`?
3. Accent color for "recruiting" badges (green, lime, or orange)?
4. Login methods: email + Kakao + Google, or social only?
5. Should non-members be able to read posts, comments and profiles?
6. Should external messenger links or IDs be blocked in posts (anti-spam)?
7. Use a mascot or illustration on the login and empty states?
8. Back end: OK to create a new Supabase project for this?
9. Allow liking your own post?
10. Like color: primary blue heart or red heart?
11. Profile: is the public range in 3.7 OK? (comments, likes and saved posts are private)
12. Should a profile show "likes received", or only posts and comments counts?
