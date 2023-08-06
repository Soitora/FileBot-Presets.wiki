# Series
**Files**: `Use Original Files selection`

**Format**:
- **Expression** 
  - `@O:\FileBot\Presets\RootPath.groovy`
  - `@O:\FileBot\Presets\Series\Path.groovy`
  - `@O:\FileBot\Presets\Series\File.groovy`

**Options**:
- **Datasource**: TheMovieDB::TV
- **Language**: English
- **Rename Action**: Rename
- **Episode Order**: Airdate
- **Match Mode**: Opportunistic
- **Keyboard Shortcut**: 1

# Series: Name only
**Files**: `Use Original Files selection`

**Format**:
- **Expression** 
  - `@O:\FileBot\Presets\Series\File.groovy`

**Options**:
- **Datasource**: TheMovieDB::TV
- **Language**: English
- **Rename Action**: Rename
- **Episode Order**: Airdate
- **Match Mode**: Opportunistic
- **Keyboard Shortcut**: 2

# Series: Pre-process
**Files**: `Use Original Files selection`

**Format**:
- **Expression** 
  - `@O:\FileBot\Presets\RootPath.groovy`
  - `{".preprocess\\"}`
  - `@O:\FileBot\Presets\Series\Path.groovy`
  - `@O:\FileBot\Presets\Series\File.groovy`

**Options**:
- **Datasource**: TheMovieDB::TV
- **Language**: English
- **Rename Action**: Rename
- **Episode Order**: Airdate
- **Match Mode**: Opportunistic
- **Keyboard Shortcut**: 3

# Movies
**Files**: `Use Original Files selection`

**Format**:
- **Expression** 
  - `@O:\FileBot\Presets\RootPath.groovy`
  - `@O:\FileBot\Presets\Movies\Path.groovy`
  - `@O:\FileBot\Presets\Movies\File.groovy`

**Options**:
- **Datasource**: TheMovieDB
- **Language**: English
- **Rename Action**: Rename
- **Episode Order**: none
- **Match Mode**: Opportunistic
- **Keyboard Shortcut**: NumPad-1

# Movies: Name only
**Files**: `Use Original Files selection`

**Format**:
- **Expression**
  - `@O:\FileBot\Presets\Movies\File.groovy`

**Options**:
- **Datasource**: TheMovieDB
- **Language**: English
- **Rename Action**: Rename
- **Episode Order**: none
- **Match Mode**: Opportunistic
- **Keyboard Shortcut**: NumPad-2

# Movies: Pre-process
**Files**: `Use Original Files selection`

**Format**:
- **Expression** 
  - `@O:\FileBot\Presets\RootPath.groovy`
  - `{".preprocess\\"}`
  - `@O:\FileBot\Presets\Movies\Path.groovy`
  - `@O:\FileBot\Presets\Movies\File.groovy`

**Options**:
- **Datasource**: TheMovieDB
- **Language**: English
- **Rename Action**: Rename
- **Episode Order**: none
- **Match Mode**: Opportunistic
- **Keyboard Shortcut**: NumPad-3