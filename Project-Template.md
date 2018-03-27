## Latest Build  
> **version 2.0** _stable_
> - Laravel PHP Framework  
> - Bootstrap v4.0.0 stable release  
> - Foundation v6 by ZURB Foundation _(second option)_  
> - MySQL Database  

## Installation 
##### GitHub 
###### 1. Create new repository in `BismitRevolution`
> - name the repository with the **ProjectName**
> - `public` repository 
> - **no** initial files (README or LICENCE) 

##### Local 
###### 1. Go to target folder using terminal 
###### 2. Create new folder with the **ProjectName**
``` 
mkdir [project name] 
```  
###### 3. Go inside the folder 
```
cd [project name]
```  
###### 4. Create Git initialization 
```
git init
```  
###### 5. Add remote from **Template** repository 
```
git remote add template https://github.com/BismitRevolution/Template.git
```  
###### 6. Retrive the template 
```
git pull origin master
```  
###### 7. Install composer 
```
composer install
```  
###### 8. Set the environment 
```
cp .env.example .env
```  
###### 9. Generate Application **key** 
```
php artisan key:generate
```  
###### 10. Test the laravel project 
```
php artisan serve
```  
###### 11. Connect to project's repository 
```
git remote add origin [repository link]
```  
###### 12. Remove template repository 
```
git remote rm template
```  
###### 13. Push to origin  
```
git push origin master
```  
Happy coding!

## Release Notes 

### Template version 2.0 
##### IMPROVEMENTS : 
###### 1. New CRUD (Create, Read, Update, Delete) style 
> - Using Laravel's Resource Route 
> - Using Laravel's Resource Controller methods 
> - Using Laravel's Resource View folder structure 
> - Added simple working CRUD database 
###### 2. View structure 
> - Rename `master.blade.php` to `main.blade.php`
> - Rename partial template to `_part.blade.php`
> - Use `layouts` for partial template 
> - Use `pages` for pages view 
> - Place `main` and `index` to root view folder 
###### 3. Asset structure 
> - Use `pages` for pages `css` and `js`

### Template version 2.0 
##### INCLUDE : 
###### 1. Base Route Configuration 
> - Added template for defining routes 
###### 2. Authentication for `user` and `admin`
> - Added working multiple authentication 
> - Added working database for authentication 
###### 3. View folder structure 
> - Use `layout` for template, including `master.blade.php` and partial template 


###### PROGRAMMING ENVIRONMENT 

> - Laravel PHP Framework
> - Foundation v6 by ZURB Foundation 
> - Bootstrap v4.0.0 beta 
> - MySQL Database

###### ABOUT US

- Aji Imawan Omi, see [full profile](https://www.linkedin.com/in/ajiimawanomi/ "see Aji on Linkedin")
