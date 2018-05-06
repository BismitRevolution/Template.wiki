## Upload FTP  
##### Hostinger Dashboard 
###### 1. Go to `File > Akun FTP`
> - FTP host 
> - FTP Username 
> - FTP Password 
> - FTP Port 
##### FileZilla or WinSCP 
###### 1. Connect to given FTP Account 
###### 2. Transfer `root` project folder to `public_html`
###### 3. Validate if there error files while transfer
###### 4. _Don't forget to close the connection !!!_

## Setting up Laravel 
##### FileZilla or WinSCP 
###### 1. Connect to given FTP Account 
###### 2. Create new folder `laravel` 
###### 3. Move all files from `root` to `laravel` 
###### 4. Move all files from `public` to `root` 
###### 5. Validate the project structure 
```
..
css/ 
fonts/ 
img/ 
js/ 
laravel/ (contains app/ bootstrap/ config/ etc) 
.htaccess 
favico.ico 
index.php 
robots.txt 
web.config  
```
###### 6. Edit file `index.php` at `root` directory 
> Change these configurations : 
```
require __DIR__.'/../vendor/autoload.php';
$app = require_once __DIR__.'/../bootstrap/app.php';
```
> Into these : 
```
require __DIR__.'/laravel/vendor/autoload.php';
$app = require_once __DIR__.'/laravel/bootstrap/app.php';
```
###### 7. _Don't forget to close the connection !!!_

## Setting up Database 
###### 1. Go to `Database > Database MySQL`
> - Database Name : uXXX_main
> - Database Username : uXXX_user
> - Database Password : ******
###### 2. Connect to given FTP Account 
###### 3. Reupload edited `.env` using correct configurations 
###### 4. Edit `database.php` at `laravel/config.php` directory 
> Change these configurations (at 'mysql' setting) : 
```
'charset' => 'utf8',
'collation' => 'utf8_unicode_ci',
```
> Into these : 
```
'charset' => 'utf8mb4',
'collation' => 'utf8mb4_unicode_ci',
```
###### 5. _Don't forget to close the connection !!!_
###### 6. Go to `Tingkat Lanjut > Akses SSH`
> - Kelola Akses SSH : Enabled 
```
ssh -p xxxxx uXXX@xxx.xxx.xxx.xxx
```
###### 7. Go to `laravel` directory 
```
cd public_html/laravel 
```
###### 8. Create migration and seed 
```
php artisan migrate:refresh --seed
```
###### 9. Browse from your web browser 

## Change the Website state to UP or DOWN 
###### 1. Go to `Tingkat Lanjut > Akses SSH`
> - Kelola Akses SSH : Enabled 
```
ssh -p xxxxx uXXX@xxx.xxx.xxx.xxx
```
###### 2. Go to `laravel` directory 
```
cd public_html/laravel 
```
###### 3. Change the state 
> Change the state to DOWN / MAINTENANCE 
```
php artisan down 
```
> Change the state to UP / STANDBY
```
php artisan up 
```
Your website is ready! 

## File Upload
###### 1. Edit `filesystem.php` at `laravel/config` directory 
> Change these configurations (at 'local' setting) : 
```
'root' => storage_path('app'),'collation' => 'utf8_unicode_ci',
```
> Into these : 
```
'root' => public_path(),'collation' => 'utf8mb4_unicode_ci',
```
###### 2. Change your upload method at `controller` at file
> Change these configurations (at 'media upload' method) : 
```
$path = $file->store(
   '/public/'.$id
);
$image_path = 'storage/'.substr($path, 7);
```
> Into these : 
```
$path = $file->store(
   '/public/'.$id
);
Storage::disk('local')->put('/public/'.$id, $file);
// $image_path = 'storage/'.substr($path, 7);
$image_path = $path;
```
###### 3. Change your public `app.php` at `bootstrap/` folder
> Add these configurations (after '$app' declaration) : 
```
$app->bind('path.public', function() {
   return __DIR__;
});
```
###### 4. Change all of your view image url at `views`
> Change these configurations (at 'url' method) : 
```
{{ url('storage/'.$photo->path) }}
```
> Into these : 
```
{{ url('public/'.$photo->path) }}
```
Your upload should be working now!