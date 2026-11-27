# Workshop 2 – MVC in Laravel (drop-in files)

Copy everything here (except this README) into the root of your Workshop 1 Laravel project, overwriting the files that are already there.

## Steps
```bash
cd ~/6CS056/6CS056-Workshop
git switch Workshop1 && git status          # must be clean
git switch -c Workshop2
# copy these files into the project, then:
rm -f resources/views/student/_form.blade.php   # only if an old one exists
php artisan optimize:clear
php artisan route:list --except-vendor      # 14 routes (7 students.*, 7 courses.*)
php artisan serve
```
Test: /students and /courses (create, invalid create, duplicate email, edit, delete), and /students/9999 should give a 404.

```bash
git add .
git commit -m "Complete Workshop 2 MVC refactor with Blade components"
git push origin Workshop2
```

## Notes
- The PDF mixes two styles: Students use `<x-layouts.app>` but the Course views use `@extends('layouts.app')`, which
  doesn't exist in the component setup. All views use `<x-layouts.app>` here, so there's one layout, one navbar, one footer.
- The navbar (`components/navbar.blade.php`) already has the Courses link (Step 15.5).
- The difficulty values `Easy/Medium/Hard` in `CourseController::rules()` and `course/_form.blade.php` must match your Week 1 migration.
- The Student/Course models assume the Week 1 column names. Your Week 1 migrations are not touched.
- Step 15 says to run `php artisan make:controller CourseController --resource --model=Course`. Running it is fine; the
  file here replaces its output.
