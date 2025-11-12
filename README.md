# Laporan Filament

Muhammad Zaidan Ahbab 4523210081

## Installation

### 1. Install Filament ke Project
```bash
composer require filament/filament:"^3.3" -W

php artisan filament:install --panels #isi dengan admin
```

### 2. Buat User Admin Untuk Login Filament
```bash
php artisan make:filament-user
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/e4b3dff9-3c7d-44b1-bbe7-0ad05a83f880" />


### 3. Buat Resource Menu
1. Wartawan

   ```bash
   php artisan make:filament-resource Wartawan --generate 
   ```
2. News
   ```bash
   php artisan make:filament-resource News --generate 
   ```
3. Komentar
   ```bash
   php artisan make:filament-resource Komentar --generate 
   ```

   ##### Maka akan muncul menu admin dari ketiga tersebut.
   <img width="1918" height="1077" alt="image" src="https://github.com/user-attachments/assets/0a51cec9-2ea2-4cba-823a-72d5cb6ccd7a" />


## Edit Resource
### 1. Wartawan
```bash
<?php

namespace App\Filament\Resources;

use App\Filament\Resources\WartawanResource\Pages;
use App\Models\Wartawan;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Form;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

class WartawanResource extends Resource
{
    protected static ?string $model = Wartawan::class;

    protected static ?string $navigationIcon = 'heroicon-o-newspaper';

    public static function form(Form $form): Form
    {
        return $form
            ->schema([
                TextInput::make('nama')
                    ->required()
                    ->maxLength(255)
                    ->label('Nama')
                    ->placeholder('Masukkan nama wartawan')
                    ->helperText('Maksimal 255 Karakter'),
                TextInput::make('email')
                    ->required()
                    ->maxLength(255)
                    ->email()
                    ->label('Email')
                    ->placeholder('Masukkan email wartawan')
                    ->helperText('Maksimal 255 Karakter'),
            ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->columns(components: [
                TextColumn::make('nama')
                    ->label('Nama')
                    ->sortable()
                    ->searchable(),
                TextColumn::make('email')
                    ->label('Email')
                    ->sortable()
                    ->searchable(),
            ])
            ->filters([
                //
            ])
            ->actions([
                Tables\Actions\EditAction::make(),
                Tables\Actions\DeleteAction::make(),
            ])
            ->bulkActions([
                Tables\Actions\BulkActionGroup::make([
                    Tables\Actions\DeleteBulkAction::make(),
                ]),
            ]);
    }

    public static function getRelations(): array
    {
        return [
            //
        ];
    }

    public static function getPages(): array
    {
        return [
            'index' => Pages\ListWartawans::route('/'),
            'create' => Pages\CreateWartawan::route('/create'),
            'edit' => Pages\EditWartawan::route('/{record}/edit'),
        ];
    }
}

```

### 2. News
```bash
<?php

namespace App\Filament\Resources;

use App\Filament\Resources\NewsResource\Pages;
use App\Models\News;
use Filament\Forms\Components\RichEditor;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Form;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;
use Illuminate\Support\HtmlString;

class NewsResource extends Resource
{
    protected static ?string $model = News::class;

    protected static ?string $navigationIcon = 'heroicon-o-rectangle-stack';

    public static function form(Form $form): Form
    {
        return $form
            ->schema([
                TextInput::make('judul')
                    ->required()
                    ->maxLength(255)
                    ->label('Judul Berita')
                    ->placeholder('Masukkan judul berita')
                    ->helperText('Maksimal 255 Karakter'),
                TextInput::make('ringkasan')
                    ->required()
                    ->maxLength(255)
                    ->label('Ringkasan Berita')
                    ->placeholder('Masukkan ringkasan berita')
                    ->helperText('Maksimal 255 Karakter'),
                Select::make('wartawan_id')
                    ->relationship('wartawan', 'nama')
                    ->required()
                    ->searchable()
                    ->preload()
                    ->label('Wartawan'),
                RichEditor::make('isi')
                    ->required()
                    ->columnSpanFull()
                    ->placeholder('Masukkan isi berita')
                    ->label('Isi Berita'),
            ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('wartawan.nama')
                    ->label('Nama Wartawan')
                    ->sortable()
                    ->searchable(),
                TextColumn::make('judul')
                    ->label('Judul Berita')
                    ->sortable()
                    ->searchable(),
                TextColumn::make('isi')
                    ->label('Isi Berita')
                    ->limit(30)
                    ->formatStateUsing(fn (string $state): HtmlString => new HtmlString($state))
                    ->sortable()
                    ->searchable(),
                TextColumn::make('ringkasan')
                    ->label('Ringkasan Berita')
                    ->limit(30)
                    ->sortable()
                    ->searchable(),
            ])
            ->filters([
                //
            ])
            ->actions([
                Tables\Actions\EditAction::make(),
                Tables\Actions\DeleteAction::make(),
            ])
            ->bulkActions([
                Tables\Actions\BulkActionGroup::make([
                    Tables\Actions\DeleteBulkAction::make(),
                ]),
            ]);
    }

    public static function getRelations(): array
    {
        return [
            //
        ];
    }

    public static function getPages(): array
    {
        return [
            'index' => Pages\ListNews::route('/'),
            'create' => Pages\CreateNews::route('/create'),
            'edit' => Pages\EditNews::route('/{record}/edit'),
        ];
    }
}

```

### 3. Komentar
```bash
<?php

namespace App\Filament\Resources;

use App\Filament\Resources\KomentarResource\Pages;
use App\Models\Komentar;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Form;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

class KomentarResource extends Resource
{
    protected static ?string $model = Komentar::class;

    protected static ?string $navigationIcon = 'heroicon-o-chat-bubble-oval-left-ellipsis';

    public static function form(Form $form): Form
    {
        return $form
            ->schema([
                TextInput::make('nama')
                    ->label('Nama Komentar')
                    ->required()
                    ->maxLength(255)
                    ->placeholder('Masukkan nama komentar')
                    ->helperText('Maksimal 255 Karakter'),
                Select::make('news_id')
                    ->label('Judul Berita')
                    ->relationship('news', 'judul')
                    ->required()
                    ->searchable()
                    ->preload(),
                TextInput::make('isi')
                    ->label('Isi Komentar')
                    ->required()
                    ->maxLength(255)
                    ->placeholder('Masukkan isi komentar')
                    ->helperText('Maksimal 255 Karakter'),
            ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('nama')
                    ->label('Nama Komentar')
                    ->sortable()
                    ->searchable(),
                TextColumn::make('news.judul')
                    ->label('Judul Berita')
                    ->sortable()
                    ->searchable(),
                TextColumn::make('isi')
                    ->label('Isi Komentar')
                    ->limit(50)
                    ->sortable()
                    ->searchable(),
            ])
            ->filters([
                //
            ])
            ->actions([
                // Tables\Actions\EditAction::make(),
                Tables\Actions\DeleteAction::make(),
            ])
            ->bulkActions([
                Tables\Actions\BulkActionGroup::make([
                    Tables\Actions\DeleteBulkAction::make(),
                ]),
            ]);
    }

    public static function getRelations(): array
    {
        return [
            //
        ];
    }

    public static function getPages(): array
    {
        return [
            'index' => Pages\ListKomentars::route('/'),
            'create' => Pages\CreateKomentar::route('/create'),
            // 'edit' => Pages\EditKomentar::route('/{record}/edit'),
        ];
    }
}

```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/576d0b64-0055-4f66-8ebd-d0f85ea3dd72" />
