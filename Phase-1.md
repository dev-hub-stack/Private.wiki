Welcome to the Private wiki!
Below is a “Phase 1 Code Book” that summarizes all of the implementations we’ve built so far. This document is intended to serve as a future reference for our foundational modules. It includes key decisions, code examples for migrations, models, Filament resources, and seeder logic. You can adjust or expand this reference document as the project evolves.

---

# Phase 1 Code Book – Foundational Modules

This code book covers the following modules:

- **Vendor Module**  
- **Product Module** (including product images)  
- **Category Module**  
- **Dealer/Account Module**  
- **Price Book Module & Bulk Price Update**  
- **Dynamic Permissions Seeder**  
- **Navigation Grouping Configuration**

---

## 1. Vendor Module

### 1.1. Migration – `create_vendors_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up()
    {
        Schema::create('vendors', function (Blueprint $table) {
            $table->id('vendor_id');
            $table->integer('tenant_id')->default(1)->notNullable();
            $table->unsignedBigInteger('account_id')->nullable(); // Optional: associate with an account
            $table->string('vendor_code', 50)->unique();
            $table->string('vendor_name', 255)->notNullable();
            $table->text('vendor_description')->nullable();
            $table->unsignedBigInteger('address_id')->nullable(); // Reference Addresses table
            $table->string('contact_first_name', 255)->nullable();
            $table->string('contact_last_name', 255)->nullable();
            $table->string('contact_phone', 50)->nullable();
            $table->string('contact_email', 255)->nullable();
            $table->string('website', 255)->nullable();
            $table->string('product_categories', 255)->nullable();
            $table->string('erp_vendor_id', 255)->nullable();
            $table->string('tax_id', 100)->nullable();
            $table->string('bank_account_number', 50)->nullable();
            $table->string('bank_routing_number', 50)->nullable();
            $table->text('additional_info')->nullable();
            $table->timestamps();

            $table->foreign('account_id')
                  ->references('account_id')->on('accounts')
                  ->onDelete('set null');
            $table->foreign('address_id')
                  ->references('address_id')->on('addresses')
                  ->onDelete('set null');
        });
    }

    public function down()
    {
        Schema::dropIfExists('vendors');
    }
};
```

### 1.2. Vendor Model – `app/Models/Vendor.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Vendor extends Model
{
    protected $primaryKey = 'vendor_id';

    protected $fillable = [
        'tenant_id',
        'account_id',
        'vendor_code',
        'vendor_name',
        'vendor_description',
        'address_id',
        'contact_first_name',
        'contact_last_name',
        'contact_phone',
        'contact_email',
        'website',
        'product_categories',
        'erp_vendor_id',
        'tax_id',
        'bank_account_number',
        'bank_routing_number',
        'additional_info',
    ];

    // Relationship with Address
    public function address()
    {
        return $this->belongsTo(Address::class, 'address_id', 'address_id');
    }

    // Relationship with Products
    public function products()
    {
        return $this->hasMany(Product::class, 'vendor_id');
    }
}
```

### 1.3. Vendor Filament Resource – `app/Filament/Resources/VendorResource.php`

```php
<?php

namespace App\Filament\Resources;

use App\Models\Vendor;
use App\Models\Address;
use Filament\Forms;
use Filament\Forms\Form;
use Filament\Forms\Components\TextInput;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Table;

class VendorResource extends Resource
{
    protected static ?string $model = Vendor::class;
    protected static ?string $navigationIcon = 'heroicon-o-truck';
    // Grouped under Account Management (or change as needed)
    protected static ?string $navigationGroup = 'Account Management';

    public static function form(Form $form): Form
    {
        return $form->schema([
            Forms\Components\Hidden::make('tenant_id')->default(1),
            Forms\Components\TextInput::make('vendor_code')
                ->label('Vendor Code')
                ->required(),
            Forms\Components\TextInput::make('vendor_name')
                ->label('Vendor Name')
                ->required(),
            Forms\Components\Textarea::make('vendor_description')
                ->label('Description'),
            // Address relationship: uses closure to load options via accessor
            Forms\Components\Select::make('address_id')
                ->label('Address')
                ->options(function () {
                    return Address::all()->pluck('full_address', 'address_id');
                })
                ->searchable()
                ->preload(),
            Forms\Components\TextInput::make('contact_first_name')
                ->label('Contact First Name'),
            Forms\Components\TextInput::make('contact_last_name')
                ->label('Contact Last Name'),
            Forms\Components\TextInput::make('contact_phone')
                ->label('Contact Phone'),
            Forms\Components\TextInput::make('contact_email')
                ->label('Contact Email')
                ->email(),
            Forms\Components\TextInput::make('website')
                ->label('Website'),
            Forms\Components\TextInput::make('product_categories')
                ->label('Product Categories'),
            Forms\Components\TextInput::make('erp_vendor_id')
                ->label('ERP Vendor ID'),
            Forms\Components\TextInput::make('tax_id')
                ->label('Tax ID'),
            Forms\Components\TextInput::make('bank_account_number')
                ->label('Bank Account Number'),
            Forms\Components\TextInput::make('bank_routing_number')
                ->label('Bank Routing Number'),
            Forms\Components\Textarea::make('additional_info')
                ->label('Additional Info'),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table->columns([
            Tables\Columns\TextColumn::make('vendor_id')->label('ID'),
            Tables\Columns\TextColumn::make('vendor_code')->label('Vendor Code'),
            Tables\Columns\TextColumn::make('vendor_name')->label('Vendor Name'),
            Tables\Columns\TextColumn::make('contact_phone')->label('Phone'),
            Tables\Columns\TextColumn::make('contact_email')->label('Email'),
            Tables\Columns\TextColumn::make('created_at')->dateTime(),
        ])
        ->actions([
            Tables\Actions\EditAction::make(),
        ]);
    }

    public static function getPages(): array
    {
        return [
            'index'  => \App\Filament\Resources\VendorResource\Pages\ListVendors::route('/'),
            'create' => \App\Filament\Resources\VendorResource\Pages\CreateVendor::route('/create'),
            'edit'   => \App\Filament\Resources\VendorResource\Pages\EditVendor::route('/{record}/edit'),
        ];
    }
}
```

---

## 2. Product Module

### 2.1. Products Migration – `create_products_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up()
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id('product_id');
            $table->integer('tenant_id')->default(1)->notNullable();
            $table->string('erp_product_id', 255)->nullable();
            $table->string('product_code', 100)->unique()->notNullable();
            $table->string('product_name', 255)->notNullable();
            $table->text('product_description')->nullable();
            // Removed product_image column (handled by product_images table)
            $table->decimal('purchase_cost', 10, 2)->nullable();
            $table->decimal('list_price', 10, 2)->nullable();
            $table->decimal('universal_price', 10, 2)->nullable();
            $table->unsignedBigInteger('vendor_id')->nullable();
            $table->unsignedBigInteger('category_id')->nullable();
            $table->boolean('reorder_enabled')->default(false);
            $table->boolean('favorite_enabled')->default(false);
            $table->boolean('is_required')->default(false);
            $table->boolean('is_active')->default(true);
            $table->timestamps();

            $table->foreign('vendor_id')
                  ->references('vendor_id')->on('vendors')
                  ->onDelete('set null');
            // Uncomment if you have a categories table:
            // $table->foreign('category_id')
            //       ->references('category_id')->on('categories')
            //       ->onDelete('set null');
        });
    }

    public function down()
    {
        Schema::dropIfExists('products');
    }
};
```

### 2.2. Product Model – `app/Models/Product.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    protected $primaryKey = 'product_id';

    protected $fillable = [
        'tenant_id',
        'erp_product_id',
        'product_code',
        'product_name',
        'product_description',
        'purchase_cost',
        'list_price',
        'universal_price',
        'vendor_id',
        'category_id',
        'reorder_enabled',
        'favorite_enabled',
        'is_required',
        'is_active',
    ];

    public function vendor()
    {
        return $this->belongsTo(Vendor::class, 'vendor_id');
    }

    // Category relationship – ensure Category model exists
    public function category()
    {
        return $this->belongsTo(\App\Models\Category::class, 'category_id');
    }

    // Product Images relationship
    public function images()
    {
        return $this->hasMany(\App\Models\ProductImage::class, 'product_id');
    }
}
```

### 2.3. Product Images Migration – `create_product_images_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up()
    {
        Schema::create('product_images', function (Blueprint $table) {
            $table->id('image_id');
            $table->unsignedBigInteger('product_id');
            $table->string('image_url', 255);
            $table->string('caption', 255)->nullable();
            $table->integer('display_order')->default(0);
            $table->timestamps();

            $table->foreign('product_id')
                  ->references('product_id')->on('products')
                  ->onDelete('cascade');
        });
    }

    public function down()
    {
        Schema::dropIfExists('product_images');
    }
};
```

### 2.4. ProductImage Model – `app/Models/ProductImage.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class ProductImage extends Model
{
    protected $primaryKey = 'image_id';

    protected $fillable = [
        'product_id',
        'image_url',
        'caption',
        'display_order',
    ];

    public function product()
    {
        return $this->belongsTo(Product::class, 'product_id');
    }
}
```

### 2.5. Product Filament Resource – `app/Filament/Resources/ProductResource.php`

```php
<?php

namespace App\Filament\Resources;

use App\Models\Product;
use Filament\Forms;
use Filament\Forms\Form;
use Filament\Forms\Components\Repeater;
use Filament\Forms\Components\FileUpload;
use Filament\Forms\Components\TextInput;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Table;
use Filament\Tables\Actions\Action;

class ProductResource extends Resource
{
    protected static ?string $model = Product::class;
    protected static ?string $navigationIcon = 'heroicon-o-cube';
    protected static ?string $navigationGroup = 'Product Management';

    public static function form(Form $form): Form
    {
        return $form->schema([
            Forms\Components\Hidden::make('tenant_id')->default(1),
            Forms\Components\TextInput::make('product_code')
                ->label('Product Code')
                ->required(),
            Forms\Components\TextInput::make('product_name')
                ->label('Product Name')
                ->required(),
            Forms\Components\Textarea::make('product_description')
                ->label('Product Description'),
            Forms\Components\TextInput::make('purchase_cost')
                ->label('Purchase Cost')
                ->numeric(),
            Forms\Components\TextInput::make('list_price')
                ->label('List Price')
                ->numeric(),
            Forms\Components\TextInput::make('universal_price')
                ->label('Universal Price')
                ->numeric(),
            Forms\Components\Select::make('vendor_id')
                ->label('Vendor')
                ->relationship('vendor', 'vendor_name')
                ->preload(),
            Forms\Components\Select::make('category_id')
                ->label('Category')
                ->relationship('category', 'category_name')
                ->preload(),
            Forms\Components\Toggle::make('reorder_enabled')
                ->label('Reorder Enabled')
                ->default(false),
            Forms\Components\Toggle::make('favorite_enabled')
                ->label('Favorite Enabled')
                ->default(false),
            Forms\Components\Toggle::make('is_active')
                ->label('Active')
                ->default(true),
            Repeater::make('images')
                ->relationship('images')
                ->schema([
                    FileUpload::make('image_url')
                        ->label('Image')
                        ->directory('product-images')
                        ->image()
                        ->required(),
                    TextInput::make('caption')
                        ->label('Caption')
                        ->maxLength(255),
                    TextInput::make('display_order')
                        ->label('Display Order')
                        ->numeric()
                        ->default(0),
                ])
                ->columns(2)
                ->columnSpan('full'),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table->columns([
            Tables\Columns\TextColumn::make('product_id')->label('ID'),
            Tables\Columns\TextColumn::make('product_code')->label('Code'),
            Tables\Columns\TextColumn::make('product_name')->label('Name'),
            Tables\Columns\TextColumn::make('list_price')->label('List Price'),
            Tables\Columns\TextColumn::make('vendor.vendor_name')->label('Vendor'),
            Tables\Columns\BooleanColumn::make('is_active')->label('Active'),
            Tables\Columns\TextColumn::make('created_at')->dateTime(),
        ])
        ->actions([
            Tables\Actions\EditAction::make(),
        ])
        ->headerActions([
            Action::make('bulkPriceUpdate')
                ->label('Bulk Price Update')
                ->url(static::getUrl('bulk-price-update'))
                ->icon('heroicon-o-arrow-path'),
        ]);
    }

    public static function getPages(): array
    {
        return [
            'index'  => \App\Filament\Resources\ProductResource\Pages\ListProducts::route('/'),
            'create' => \App\Filament\Resources\ProductResource\Pages\CreateProduct::route('/create'),
            'edit'   => \App\Filament\Resources\ProductResource\Pages\EditProduct::route('/{record}/edit'),
            'bulk-price-update' => \App\Filament\Resources\ProductResource\Pages\BulkPriceUpdate::route('/bulk-price-update'),
        ];
    }
}
```

---

## 3. Category Module

### 3.1. Categories Migration – `create_categories_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up()
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id('category_id');
            $table->integer('tenant_id')->default(1)->notNullable();
            $table->unsignedBigInteger('parent_category_id')->nullable();
            $table->string('category_name', 255)->notNullable();
            $table->text('description')->nullable();
            $table->boolean('is_active')->default(true);
            $table->timestamps();

            $table->foreign('parent_category_id')
                  ->references('category_id')->on('categories')
                  ->onDelete('set null');
        });
    }

    public function down()
    {
        Schema::dropIfExists('categories');
    }
};
```

### 3.2. Category Model – `app/Models/Category.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    protected $primaryKey = 'category_id';

    protected $fillable = [
        'tenant_id',
        'parent_category_id',
        'category_name',
        'description',
        'is_active',
    ];

    public function children()
    {
        return $this->hasMany(Category::class, 'parent_category_id');
    }

    public function parent()
    {
        return $this->belongsTo(Category::class, 'parent_category_id');
    }
}
```

### 3.3. Category Filament Resource – `app/Filament/Resources/CategoryResource.php`

```php
<?php

namespace App\Filament\Resources;

use App\Models\Category;
use Filament\Forms;
use Filament\Forms\Form;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Table;

class CategoryResource extends Resource
{
    protected static ?string $model = Category::class;
    protected static ?string $navigationIcon = 'heroicon-o-tag';
    protected static ?string $navigationGroup = 'Product Management';

    public static function form(Form $form): Form
    {
        return $form->schema([
            Forms\Components\Hidden::make('tenant_id')->default(1),
            Forms\Components\Select::make('parent_category_id')
                ->label('Parent Category')
                ->options(Category::all()->pluck('category_name', 'category_id'))
                ->searchable()
                ->placeholder('No parent category'),
            Forms\Components\TextInput::make('category_name')
                ->label('Category Name')
                ->required(),
            Forms\Components\Textarea::make('description')
                ->label('Description'),
            Forms\Components\Toggle::make('is_active')
                ->label('Active')
                ->default(true),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table->columns([
            Tables\Columns\TextColumn::make('category_id')->label('ID'),
            Tables\Columns\TextColumn::make('category_name')->label('Name'),
            Tables\Columns\TextColumn::make('parent.category_name')
                ->label('Parent Category')
                ->default('-'),
            Tables\Columns\BooleanColumn::make('is_active')->label('Active'),
            Tables\Columns\TextColumn::make('created_at')->dateTime(),
        ])
        ->actions([
            Tables\Actions\EditAction::make(),
        ]);
    }

    public static function getPages(): array
    {
        return [
            'index'  => \App\Filament\Resources\CategoryResource\Pages\ListCategories::route('/'),
            'create' => \App\Filament\Resources\CategoryResource\Pages\CreateCategory::route('/create'),
            'edit'   => \App\Filament\Resources\CategoryResource\Pages\EditCategory::route('/{record}/edit'),
        ];
    }
}
```

---

## 4. Dealer/Account Module

### 4.1. Accounts Migration – `create_accounts_table.php`

_(This migration should be timestamped after Price Books)_

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up()
    {
        Schema::create('accounts', function (Blueprint $table) {
            $table->id('account_id');
            $table->integer('tenant_id')->default(1)->notNullable();
            $table->string('quickbooks_id', 255)->nullable();
            $table->string('account_name', 255)->notNullable();
            $table->string('legal_name', 255)->nullable();
            $table->unsignedBigInteger('parent_account_id')->nullable();
            $table->unsignedBigInteger('billing_contact')->nullable();
            $table->enum('account_type', ['Lead', 'Prospect', 'Dealer', 'Vendor'])->notNullable();
            $table->enum('account_stage', ['Inquiry', 'Presentation', 'Agreement Sent', 'Initial Order', 'Dealer Onboarded'])->notNullable();
            $table->enum('account_source', ['Website', 'Referral', 'Event', 'Cold Call', 'Other'])->notNullable();
            $table->string('industry', 255)->nullable();
            $table->string('website', 255)->nullable();
            $table->string('phone', 50)->nullable();
            $table->string('email', 255)->nullable();
            $table->unsignedBigInteger('assigned_sales_rep')->nullable();
            $table->unsignedBigInteger('assigned_price_book_id')->nullable();
            $table->enum('order_frequency', ['Frequent', 'Occasional', 'Inactive'])->default('Inactive');
            $table->dateTime('last_order_date')->nullable();
            $table->enum('dealer_status', ['Active', 'Inactive Not Buying'])->default('Active');
            $table->enum('status', ['Active', 'Inactive', 'Converted'])->default('Active');
            $table->boolean('is_required')->default(false);
            $table->decimal('annual_revenue', 12, 2)->nullable();
            $table->string('vertical', 255)->nullable();
            $table->string('other_vertical', 255)->nullable();
            $table->integer('water_treatment_sales')->default(0);
            $table->integer('num_of_trucks')->default(0);
            $table->boolean('on_consignment')->default(false);
            $table->boolean('lift_gate_needed')->default(false);
            $table->boolean('private_label')->default(false);
            $table->string('erp_id', 255)->nullable();
            $table->text('additional_notes')->nullable();
            $table->unsignedBigInteger('created_by')->nullable();
            $table->timestamps();

            $table->foreign('parent_account_id')->references('account_id')->on('accounts')->onDelete('set null');
            $table->foreign('billing_contact')->references('user_id')->on('users')->onDelete('set null');
            $table->foreign('assigned_sales_rep')->references('user_id')->on('users')->onDelete('set null');
            $table->foreign('assigned_price_book_id')->references('price_book_id')->on('price_books')->onDelete('set null');
            $table->foreign('created_by')->references('user_id')->on('users')->onDelete('set null');
        });
    }

    public function down()
    {
        Schema::dropIfExists('accounts');
    }
};
```

### 4.2. Account Model – `app/Models/Account.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Account extends Model
{
    protected $primaryKey = 'account_id';

    protected $fillable = [
        'tenant_id',
        'quickbooks_id',
        'account_name',
        'legal_name',
        'parent_account_id',
        'billing_contact',
        'account_type',
        'account_stage',
        'account_source',
        'industry',
        'website',
        'phone',
        'email',
        'assigned_sales_rep',
        'assigned_price_book_id',
        'order_frequency',
        'last_order_date',
        'dealer_status',
        'status',
        'is_required',
        'annual_revenue',
        'vertical',
        'other_vertical',
        'water_treatment_sales',
        'num_of_trucks',
        'on_consignment',
        'lift_gate_needed',
        'private_label',
        'erp_id',
        'additional_notes',
        'created_by',
    ];

    // Relationships
    public function orders()
    {
        return $this->hasMany(Order::class, 'account_id');
    }

    public function billingContact()
    {
        return $this->belongsTo(User::class, 'billing_contact');
    }
}
```

### 4.3. Account Filament Resource – `app/Filament/Resources/AccountResource.php`

_(Update the navigation group as follows)_

```php
<?php

namespace App\Filament\Resources;

use App\Models\Account;
use Filament\Forms;
use Filament\Forms\Form;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Table;

class AccountResource extends Resource
{
    protected static ?string $model = Account::class;
    protected static ?string $navigationIcon = 'heroicon-o-user-group';
    protected static ?string $navigationGroup = 'Account Management';

    public static function form(Form $form): Form
    {
        return $form->schema([
            // Basic account information, as per schema
            Forms\Components\Hidden::make('tenant_id')->default(1),
            Forms\Components\TextInput::make('account_name')
                ->label('Account Name')
                ->required(),
            Forms\Components\TextInput::make('legal_name')
                ->label('Legal Name'),
            Forms\Components\TextInput::make('phone')
                ->label('Phone'),
            Forms\Components\TextInput::make('email')
                ->label('Email')
                ->email(),
            // Additional fields
            Forms\Components\Select::make('assigned_price_book_id')
                ->label('Price Book')
                ->relationship('priceBook', 'name')
                ->preload(),
            // Additional account fields (financial, profile, etc.) here...
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table->columns([
            Tables\Columns\TextColumn::make('account_id')->label('ID'),
            Tables\Columns\TextColumn::make('account_name')->label('Account Name'),
            Tables\Columns\TextColumn::make('phone')->label('Phone'),
            Tables\Columns\TextColumn::make('email')->label('Email'),
            Tables\Columns\TextColumn::make('created_at')->dateTime(),
        ])
        ->actions([
            Tables\Actions\EditAction::make(),
        ]);
    }

    public static function getPages(): array
    {
        return [
            'index'  => \App\Filament\Resources\AccountResource\Pages\ListAccounts::route('/'),
            'create' => \App\Filament\Resources\AccountResource\Pages\CreateAccount::route('/create'),
            'edit'   => \App\Filament\Resources\AccountResource\Pages\EditAccount::route('/{record}/edit'),
        ];
    }
}
```

---

## 5. Price Book Module & Bulk Price Update

### 5.1. Price Books Migration – `create_price_books_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up()
    {
        Schema::create('price_books', function (Blueprint $table) {
            $table->id('price_book_id');
            $table->integer('tenant_id')->default(1)->notNullable();
            $table->string('name', 255)->notNullable();
            $table->text('description')->nullable();
            $table->date('valid_from')->nullable();
            $table->date('valid_to')->nullable();
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->decimal('discount_percentage', 5, 2)->default(0.00);
            $table->enum('dealer_group', ['Standard', 'Premium', 'Custom'])->nullable();
            $table->unsignedBigInteger('created_by')->nullable();
            $table->timestamps();

            $table->foreign('created_by')
                  ->references('user_id')->on('users')
                  ->onDelete('set null');
        });
    }

    public function down()
    {
        Schema::dropIfExists('price_books');
    }
};
```

### 5.2. PriceBook Model – `app/Models/PriceBook.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class PriceBook extends Model
{
    protected $primaryKey = 'price_book_id';

    protected $fillable = [
        'tenant_id',
        'name',
        'description',
        'valid_from',
        'valid_to',
        'status',
        'discount_percentage',
        'dealer_group',
        'created_by',
    ];

    // Relationship to get the creator user (if needed)
    public function creator()
    {
        return $this->belongsTo(\App\Models\User::class, 'created_by');
    }
}
```

### 5.3. PriceBook Filament Resource – `app/Filament/Resources/PriceBookResource.php`

```php
<?php

namespace App\Filament\Resources;

use App\Models\PriceBook;
use Filament\Forms;
use Filament\Forms\Form;
use Filament\Resources\Resource;
use Filament\Tables;
use Filament\Tables\Table;

class PriceBookResource extends Resource
{
    protected static ?string $model = PriceBook::class;
    protected static ?string $navigationIcon = 'heroicon-o-credit-card';
    protected static ?string $navigationGroup = 'Product Management';

    public static function form(Form $form): Form
    {
        return $form->schema([
            Forms\Components\Hidden::make('tenant_id')->default(1),
            Forms\Components\TextInput::make('name')
                ->label('Price Book Name')
                ->required(),
            Forms\Components\Textarea::make('description')
                ->label('Description'),
            Forms\Components\DatePicker::make('valid_from')
                ->label('Valid From'),
            Forms\Components\DatePicker::make('valid_to')
                ->label('Valid To'),
            Forms\Components\Select::make('status')
                ->label('Status')
                ->options([
                    'Active' => 'Active',
                    'Inactive' => 'Inactive',
                ])
                ->default('Active'),
            Forms\Components\TextInput::make('discount_percentage')
                ->label('Discount Percentage')
                ->numeric()
                ->default(0.00),
            Forms\Components\Select::make('dealer_group')
                ->label('Dealer Group')
                ->options([
                    'Standard' => 'Standard',
                    'Premium' => 'Premium',
                    'Custom' => 'Custom',
                ]),
            Forms\Components\Select::make('created_by')
                ->label('Created By')
                ->options(function () {
                    return \App\Models\User::all()->pluck('name', 'user_id');
                })
                ->searchable()
                ->preload(),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table->columns([
            Tables\Columns\TextColumn::make('price_book_id')->label('ID'),
            Tables\Columns\TextColumn::make('name')->label('Name'),
            Tables\Columns\TextColumn::make('discount_percentage')->label('Discount %'),
            Tables\Columns\TextColumn::make('dealer_group')->label('Dealer Group'),
            Tables\Columns\TextColumn::make('valid_from')->date(),
            Tables\Columns\TextColumn::make('valid_to')->date(),
            Tables\Columns\TextColumn::make('created_at')->dateTime(),
        ])
        ->actions([
            Tables\Actions\EditAction::make(),
        ]);
    }

    public static function getPages(): array
    {
        return [
            'index'  => \App\Filament\Resources\PriceBookResource\Pages\ListPriceBooks::route('/'),
            'create' => \App\Filament\Resources\PriceBookResource\Pages\CreatePriceBook::route('/create'),
            'edit'   => \App\Filament\Resources\PriceBookResource\Pages\EditPriceBook::route('/{record}/edit'),
        ];
    }
}
```

### 5.4. Bulk Price Update Page

#### 5.4.1. Create the Page – `app/Filament/Resources/ProductResource/Pages/BulkPriceUpdate.php`

```php
<?php

namespace App\Filament\Resources\ProductResource\Pages;

use App\Filament\Resources\ProductResource;
use Filament\Forms;
use Filament\Forms\Form;
use Filament\Resources\Pages\Page;
use Illuminate\Support\Facades\DB;

class BulkPriceUpdate extends Page implements Forms\Contracts\HasForms
{
    use Forms\Concerns\InteractsWithForms;

    public string $updateType = 'Increase';
    public float $priceChangePercent = 0.0;

    protected static string $resource = ProductResource::class;
    protected static string $view = 'filament.resources.product-resource.pages.bulk-price-update';

    protected function getFormSchema(): array
    {
        return [
            Forms\Components\Select::make('updateType')
                ->label('Update Type')
                ->options([
                    'Increase' => 'Increase',
                    'Decrease' => 'Decrease',
                    'Fixed'    => 'Fixed Override',
                ])
                ->required(),
            Forms\Components\TextInput::make('priceChangePercent')
                ->label('Price Change (%) or New Price')
                ->numeric()
                ->required(),
        ];
    }

    public function submit(): void
    {
        $data = $this->form->getState();
        $updateType = $data['updateType'];
        $changeValue = (float)$data['priceChangePercent'];

        DB::transaction(function () use ($updateType, $changeValue) {
            $products = \App\Models\Product::all();
            foreach ($products as $product) {
                $oldPrice = $product->list_price;
                $newPrice = $oldPrice;
                if ($updateType === 'Increase') {
                    $newPrice = $oldPrice * (1 + $changeValue / 100);
                } elseif ($updateType === 'Decrease') {
                    $newPrice = $oldPrice * (1 - $changeValue / 100);
                } elseif ($updateType === 'Fixed') {
                    $newPrice = $changeValue;
                }
                $product->update(['list_price' => $newPrice]);
            }
        });

        $this->notify('success', 'Bulk price update applied successfully.');
    }
}
```

#### 5.4.2. Blade View for BulkPriceUpdate –  
Create file at:  
`resources/views/filament/resources/product-resource/pages/bulk-price-update.blade.php`

```blade
<x-filament::page>
    <form wire:submit.prevent="submit">
        {{ $this->form }}
        <x-filament::button type="submit" class="mt-4">
            Apply Price Update
        </x-filament::button>
    </form>
</x-filament::page>
```

---

## 6. Dynamic Permissions Seeder

### 6.1. Seeder – `DynamicPermissionsSeeder.php`

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Permission;

class DynamicPermissionsSeeder extends Seeder
{
    public function run()
    {
        $modules = [
            'users',
            'orders',
            'products',
            'categories',
            'roles',
            'permissions',
            'dealers',  // or accounts if preferred
            // add other modules as needed...
        ];

        $operations = [
            'create',
            'read',
            'update',
            'delete',
        ];

        foreach ($modules as $module) {
            foreach ($operations as $operation) {
                $permissionName = "$module.$operation";

                Permission::firstOrCreate(
                    ['permission_name' => $permissionName],
                    ['description' => "Allows a user to $operation $module"]
                );
            }
        }
    }
}
```

_(Run seeder with `php artisan db:seed --class=DynamicPermissionsSeeder`.)_

---

## 7. Navigation Grouping

### 7.1. Grouping in Filament Resource Files

Update the `$navigationGroup` property in each resource file accordingly:

- **Product Management:**  
  In `ProductResource.php`, `CategoryResource.php`, and `PriceBookResource.php`:
  ```php
  protected static ?string $navigationGroup = 'Product Management';
  ```

- **Account Management:**  
  In `AccountResource.php`, `VendorResource.php`, and `DealerResource.php` (if applicable):
  ```php
  protected static ?string $navigationGroup = 'Account Management';
  ```

After updating, clear caches:

```bash
php artisan view:clear
php artisan config:clear
```

---

## Final Steps

1. **Migrate the Database and Seed Data:**

   ```bash
   php artisan migrate:fresh --seed
   ```

2. **Test Each Module in the Filament Admin Panel:**

   - Check navigation: You should see separate groups ("Product Management" and "Account Management").
   - Test creating/editing records for Vendors, Products (including uploading multiple images), Categories, Accounts, and Price Books.
   - Verify Bulk Price Update functionality on the product listing page.

---

This completes Phase 1. This code book documents the migrations, models, and Filament resources that form the foundational modules. It can serve as your reference for further development or future modifications.

Would you like to proceed with Phase 2 (Sales Pipeline & Orders), or do you need any adjustments in Phase 1?