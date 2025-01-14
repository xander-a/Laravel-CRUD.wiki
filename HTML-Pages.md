# Add the master template to /views/layouts
```html
<html>
    <head>
        <title>@yield('title')</title>
    </head>
    <body>
        @section('header')
            <a href="{{ route('news.index') }}">Home</a> | <a href="{{ route('news.create') }}">Add News</a>
        @show
        
        @if(Session::has('flash_message'))
            <div style="color:green; border:1px solid #aaa; padding:4px; margin-top:10px">
                {{ Session::get('flash_message') }}
            </div>
        @endif

        @if($errors->any())
            <div style="color:red; border:1px solid #aaa; padding:4px; margin-top:10px">
                @foreach($errors->all() as $error)
                    {{ $error }}
                @endforeach
            </div>
        @endif
        
        <div>           
            @yield('content')
        </div>
        
        <div>
            Footer @ 2016
        </div>  
    </body>
</html>
```

# Create HTML on /views/news
```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
    @parent
    // you can add something here
@endsection

@section('content')

    <h1>{{ $title }}</h1>

    <form action="{{ route('news.store') }}" method="POST">
    @csrf

    <table>
        <tr>
            <td><label for="title" class="control-label">Title</label></td>
            <td><input type="text" id="title" name="title" class="form-control" size="64"></td>
        </tr>
        <tr>
            <td><label for="slug" class="control-label">Slug</label></td>
            <td><input type="text" id="slug" name="slug" class="form-control" size="64"></td>
        </tr>
        <tr>
            <td><label for="category" class="control-label">Category</label></td>
            <td>
                <select id="category" name="category" class="form-control">
                    <option value="" selected>Select Category</option>
                    <option value="Politics">Politics</option>
                    <option value="Sports">Sports</option>
                    <option value="International">International</option>
                </select>
            </td>
        </tr>
        <tr>
            <td><label for="author" class="control-label">Author</label></td>
            <td>
                <select id="author" name="author" class="form-control">
                    <option value="" selected>Select Author</option>
                    <option value="John">John</option>
                    <option value="Tom">Tom</option>
                    <option value="Jack">Jack</option>
                </select>
            </td>
        </tr>
        <tr>
            <td valign="top"><label for="short_description" class="control-label">Short Description</label></td>
            <td>
                <textarea id="short_description" name="short_description" class="form-control"></textarea>
            </td>
        </tr>
        <tr>
            <td valign="top"><label for="full_content" class="control-label">Full Content</label></td>
            <td>
                <textarea id="full_content" name="full_content" class="form-control"></textarea>
            </td>
        </tr>
        <tr>
            <td></td>
            <td>
                <button type="submit" class="btn btn-submit">Submit</button>
            </td>
        </tr>
    </table>
</form>


@endsection
```

# Edit HTML
```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
@parent
// you can add something here
@endsection

@section('content')

<h1>{{ $title }}</h1>

<form method="POST" action="{{ route('news.update', $news->id) }}">
    @csrf
    @method('PATCH')

    <table>
        <tr>
            <td><label for="title">Title</label></td>
            <td><input type="text" name="title" id="title" class="form-control" size="64"
                    value="{{ old('title', $news->title) }}"></td>
        </tr>
        <tr>
            <td><label for="slug">Slug</label></td>
            <td><input type="text" name="slug" id="slug" class="form-control" size="64"
                    value="{{ old('slug', $news->slug) }}"></td>
        </tr>
        <tr>
            <td><label for="category">Category</label></td>
            <td>
                <select name="category" id="category" class="form-control">
                    <option value="">Select Category</option>
                    <option value="Politics" {{ old('category', $news->category) == 'Politics' ? 'selected' : '' }}>
                        Politics</option>
                    <option value="Sports" {{ old('category', $news->category) == 'Sports' ? 'selected' : '' }}>Sports
                    </option>
                    <option value="International" {{ old('category', $news->category) == 'International' ? 'selected' : '' }}>International</option>
                </select>
            </td>
        </tr>
        <tr>
            <td><label for="author">Author</label></td>
            <td>
                <select name="author" id="author" class="form-control">
                    <option value="">Select Author</option>
                    <option value="John" {{ old('author', $news->author) == 'John' ? 'selected' : '' }}>John</option>
                    <option value="Tom" {{ old('author', $news->author) == 'Tom' ? 'selected' : '' }}>Tom</option>
                    <option value="Jack" {{ old('author', $news->author) == 'Jack' ? 'selected' : '' }}>Jack</option>
                </select>
            </td>
        </tr>
        <tr>
            <td valign="top"><label for="short_description">Short Description</label></td>
            <td>
                <textarea name="short_description" id="short_description"
                    class="form-control">{{ old('short_description', $news->short_description) }}</textarea>
            </td>
        </tr>
        <tr>
            <td valign="top"><label for="full_content">Full Content</label></td>
            <td>
                <textarea name="full_content" id="full_content"
                    class="form-control">{{ old('full_content', $news->full_content) }}</textarea>
            </td>
        </tr>
        <tr>
            <td></td>
            <td><button type="submit" class="btn btn-submit">Submit</button></td>
        </tr>
    </table>
</form>


@endsection
```

# Index HTML
```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
    @parent
    {{-- you can add something here --}}
@endsection

@section('content') 
    <h1>News</h1>
    
    @foreach ($news as $data)
        <div style="width:60%; border-bottom:1px solid #aaa">
            
                <a href="{{ route('news.show', $data->slug) }}"><strong>{{ $data->title }}</strong></a>
                <br>                
                 
                <div>
                    <span style="float:left"> 
                        Category: {{ $data->category }} | Author: {{ $data->author }} | Published on: {{ $data->created_at }} |
                        <a href="{{ route('news.edit', $data->id) }}">Edit</a>  
                    </span> 
                    
                    <!-- Delete button using plain HTML -->
                    <form method="POST" action="{{ route('news.destroy', $data->id) }}" onsubmit="return confirm('Are you sure you want to delete?')">
                        @csrf
                        @method('DELETE')
                        <button type="submit">Delete</button>
                    </form>
                    <!-- End Delete button -->
                </div>
            
            {{ $data->short_description }}
        </div>
    @endforeach
    
    <!-- Showing Pagination Links -->
    <style>
        ul {display:inline-block}
        li {display:inline; padding:5px}
    </style>    
    <div> {{ $news->links() }} </div>
    <!-- End Showing Pagination Links -->
        
@endsection

```

# Show HTML
```
@extends('layouts.master')

@section('title', $news->title)

@section('sidebar')
    @parent
    // you can add something here
@endsection

@section('content') 
    <h1>{{ $news->title }}</h1>
    
    Category: {{ $news->category }} | Author: {{ $news->author }} | Published on: {{ $news->created_at }}
    
    {{ $news->full_content }}
    
@endsection 
```
