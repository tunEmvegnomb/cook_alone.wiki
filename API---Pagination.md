<html>
<body>
<!--StartFragment--><h1>목표</h1>
<hr>
<ul>
<li>1900여 개가 넘는 레시피 데이터를 게시판 형식으로 데이터를 잘라 페이지네이션을 구현!</li>
<li>리스트페이지를 로딩하는 시간을 줄이기</li>
<li>list.html 과 연관</li>
<li><a href="http://post.views.py">post.views.py</a> 의 def view_list와 연관</li>
<li>django paginate 라이브러리 사용하기</li>
</ul>
<p><a href="https://docs.djangoproject.com/en/4.0/topics/pagination/">Pagination | Django documentation | Django</a></p>
<h1>로직</h1>
<hr>
<h3>페이지네이션 기본 로직</h3>
<ol>
<li>
<p>django.core.paginate 라이브러리를 임포트</p>
</li>
<li>
<p>페이지네이트에 사용할 데이터를 paginate(데이터,나눌 갯수)</p>
<p><a href="https://stackoverflow.com/questions/44033670/python-django-rest-framework-unorderedobjectlistwarning/44036414">Python Django Rest Framework UnorderedObjectListWarning</a></p>
</li>
<li>
<p>페이지네이트 번호 확인</p>
</li>
</ol>
<h3>현재 상태(view_search)</h3>
<ol>
<li>모든 레시피 정보를 불러옴</li>
<li>모든 레시피에서 테이블 각 필드를 불러옴</li>
<li>불러온 데이터를 정제하기</li>
<li>doc에 묶어 오브젝트와 밸류를 따로 넣어서 리턴</li>
</ol>
<h3>로직 의사코드</h3>
<ol>
<li>모든 레시피 정보를 아이디 역순으로 정렬한 쿼리셋으로 불러옴</li>
<li>페이지네이션으로 데이터를 15개 기준으로 잘라냄</li>
<li>페이지 번호를 request.GET.get(’page’)으로 받아오기</li>
<li>페이지 번호에 맞는 데이터 초기화</li>
<li>밸류를 잘라낸 데이터를 기준으로 정제하기</li>
<li>doc에 넣어서 보내기</li>
</ol>
<h1>개발명세</h1>
<hr>


API | Endpoint | Method | Request | Response
-- | -- | -- | -- | --
  |   |   |   |  


<h1>코드</h1>
<hr>
<ul>
<li>
<p><a href="http://post.views.py">post.views.py</a></p>
<pre><code class="language-python">def view_search(request):
    total = Recipe.objects.count()
    # recipes = Recipe.objects.all()
    all_recipes = Recipe.objects.get_queryset().order_by('-id')

    # &lt;&lt;&lt;--- 페이지네이션 --- #
    paginator = Paginator(all_recipes, 15)
    page_number = request.GET.get('page')
    p_recipe = paginator.page(page_number).object_list
    page_obj = paginator.page(page_number)
    # 페이지 인덱스 번호 구하기
    page_index = []
    page_digit = len(str(page_obj.number-1))
    if page_digit == 1:
        page_firstNum = 0
    else:
        page_firstNum = int(str(page_obj.number - 1)[0])
    for page in range(1, 11):
        page = page_firstNum * 10 + page
        page_index.append(page)

    # --- 페이지네이션 ---&gt;&gt;&gt; #

    all_recipe = list(p_recipe.values('id', 'title', 'img_url', 'img_file', 'author_id'))
    # !!카드 속 좋아요, 작성자 보이기!!
    # for a in range(total):
    for index, recipe in enumerate(all_recipe):
        # print(f'index-&gt;{index}, recipe-&gt;{recipe}')
        num = LikeModel.objects.filter(like_recipe_id=index).count()
        id = all_recipe[index]['author_id']
        try:
            author = UserModel.objects.get(id=id)
            author = str(author)
        except:
            author = &quot;혼자서도 잘해요리&quot;
        all_recipe[index]['like_num'] = num
        all_recipe[index]['author'] = author
    # all_recipe.reverse()

    # !!최신순, 인기순 필터 만들기!!
    like_sort_list = sorted(all_recipe, key=lambda d: d['like_num'])
    like_sort_list.reverse()

    timecost = [&quot;10분&quot;, &quot;20분&quot;, &quot;30분&quot;, &quot;60분&quot;]
    difficulty = [&quot;상&quot;, &quot;중&quot;, &quot;하&quot;]
    doc = {
        'recipes': all_recipe,
        'timecost': timecost,
        'difficulty': difficulty,
        'like_sort_list': like_sort_list,
        'page_obj': page_obj,
        'page_index':page_index
    }
    # print(f'페이지-&gt;{page_number}, 리스트-&gt;{all_recipes}')

    if request.method == 'GET':
        print(f'doc--&gt;{doc}')
        return render(request, 'list.html', doc)
    elif request.method == 'POST':
        searched = request.POST.get('searched', '')

        search_list = []

        # !!검색기능 만들기!!
        for i in range(total):
            title = Recipe.objects.all().values()[i]['title']  # 제목 꺼내오기

            if searched in title:  # 타이틀에 내가 원하는 이름이 있다면
                search_list.append(Recipe.objects.all().values()[i])  # 내가 원하는 데이터 만으로 쿼리셋으로 만든다
        doc['searched'] = searched  # 앞에서 선언해준 doc에 새로 만든 키값을 추가한다
        doc['search_list'] = search_list
        return render(request, 'list.html', doc, page_obj)
</code></pre>
</li>
<li>
<p>list.html</p>
<pre><code class="language-html">... pagination index bar
&lt;div class=&quot;footer_paginator&quot;&gt;
        {% if page_obj.has_previous %}
            &lt;a href=&quot;?page=1&quot;&gt; ◁ &lt;/a&gt;
            &lt;a href=&quot;?page={{ page_obj.previous_page_number }}&quot;&gt; &lt; &lt;/a&gt;
        {% endif %}
        {% for p in page_index %}
            &lt;a href=&quot;?page={{ p }}&quot;&gt;{{ p }}&lt;/a&gt;
        {% endfor %}
        {% if page_obj.has_next %}
            &lt;a href=&quot;?page={{ page_obj.next_page_number }}&quot;&gt; &gt; &lt;/a&gt;
            &lt;a href=&quot;?page={{ page_obj.paginator.num_pages }}&quot;&gt; ▷ &lt;/a&gt;
        {% endif %}

    &lt;/div&gt;
</code></pre>
</li>
</ul>
<!--EndFragment-->
</body>
</html># 목표

---

- 1900여 개가 넘는 레시피 데이터를 게시판 형식으로 데이터를 잘라 페이지네이션을 구현!
- 리스트페이지를 로딩하는 시간을 줄이기
- list.html 과 연관
- [[post.views.py](http://post.views.py/)](http://post.views.py) 의 def view_list와 연관
- django paginate 라이브러리 사용하기

[[Pagination | Django documentation | Django](https://docs.djangoproject.com/en/4.0/topics/pagination/)](https://docs.djangoproject.com/en/4.0/topics/pagination/)

# 로직

---

### 페이지네이션 기본 로직

1. django.core.paginate 라이브러리를 임포트
2. 페이지네이트에 사용할 데이터를 paginate(데이터,나눌 갯수)
    
    [[Python Django Rest Framework UnorderedObjectListWarning](https://stackoverflow.com/questions/44033670/python-django-rest-framework-unorderedobjectlistwarning/44036414)](https://stackoverflow.com/questions/44033670/python-django-rest-framework-unorderedobjectlistwarning/44036414)
    
3. 페이지네이트 번호 확인

### 현재 상태(view_search)

1. 모든 레시피 정보를 불러옴
2. 모든 레시피에서 테이블 각 필드를 불러옴
3. 불러온 데이터를 정제하기
4. doc에 묶어 오브젝트와 밸류를 따로 넣어서 리턴

### 로직 의사코드

1. 모든 레시피 정보를 아이디 역순으로 정렬한 쿼리셋으로 불러옴
2. 페이지네이션으로 데이터를 15개 기준으로 잘라냄
3. 페이지 번호를 request.GET.get(’page’)으로 받아오기
4. 페이지 번호에 맞는 데이터 초기화
5. 밸류를 잘라낸 데이터를 기준으로 정제하기
6. doc에 넣어서 보내기

# 개발명세

---

| API | Endpoint | Method | Request | Response |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

# 코드

---

- [post.views.py](http://post.views.py/)
    
    ```python
    def view_search(request):
        total = Recipe.objects.count()
        # recipes = Recipe.objects.all()
        all_recipes = Recipe.objects.get_queryset().order_by('-id')
    
        # <<<--- 페이지네이션 --- #
        paginator = Paginator(all_recipes, 15)
        page_number = request.GET.get('page')
        p_recipe = paginator.page(page_number).object_list
        page_obj = paginator.page(page_number)
        # 페이지 인덱스 번호 구하기
        page_index = []
        page_digit = len(str(page_obj.number-1))
        if page_digit == 1:
            page_firstNum = 0
        else:
            page_firstNum = int(str(page_obj.number - 1)[0])
        for page in range(1, 11):
            page = page_firstNum * 10 + page
            page_index.append(page)
    
        # --- 페이지네이션 --->>> #
    
        all_recipe = list(p_recipe.values('id', 'title', 'img_url', 'img_file', 'author_id'))
        # !!카드 속 좋아요, 작성자 보이기!!
        # for a in range(total):
        for index, recipe in enumerate(all_recipe):
            # print(f'index->{index}, recipe->{recipe}')
            num = LikeModel.objects.filter(like_recipe_id=index).count()
            id = all_recipe[index]['author_id']
            try:
                author = UserModel.objects.get(id=id)
                author = str(author)
            except:
                author = "혼자서도 잘해요리"
            all_recipe[index]['like_num'] = num
            all_recipe[index]['author'] = author
        # all_recipe.reverse()
    
        # !!최신순, 인기순 필터 만들기!!
        like_sort_list = sorted(all_recipe, key=lambda d: d['like_num'])
        like_sort_list.reverse()
    
        timecost = ["10분", "20분", "30분", "60분"]
        difficulty = ["상", "중", "하"]
        doc = {
            'recipes': all_recipe,
            'timecost': timecost,
            'difficulty': difficulty,
            'like_sort_list': like_sort_list,
            'page_obj': page_obj,
            'page_index':page_index
        }
        # print(f'페이지->{page_number}, 리스트->{all_recipes}')
    
        if request.method == 'GET':
            print(f'doc-->{doc}')
            return render(request, 'list.html', doc)
        elif request.method == 'POST':
            searched = request.POST.get('searched', '')
    
            search_list = []
    
            # !!검색기능 만들기!!
            for i in range(total):
                title = Recipe.objects.all().values()[i]['title']  # 제목 꺼내오기
    
                if searched in title:  # 타이틀에 내가 원하는 이름이 있다면
                    search_list.append(Recipe.objects.all().values()[i])  # 내가 원하는 데이터 만으로 쿼리셋으로 만든다
            doc['searched'] = searched  # 앞에서 선언해준 doc에 새로 만든 키값을 추가한다
            doc['search_list'] = search_list
            return render(request, 'list.html', doc, page_obj)
    ```
    
- list.html
    
    ```html
    ... pagination index bar
    <div class="footer_paginator">
            {% if page_obj.has_previous %}
                <a href="?page=1"> ◁ </a>
                <a href="?page={{ page_obj.previous_page_number }}"> < </a>
            {% endif %}
            {% for p in page_index %}
                <a href="?page={{ p }}">{{ p }}</a>
            {% endfor %}
            {% if page_obj.has_next %}
                <a href="?page={{ page_obj.next_page_number }}"> > </a>
                <a href="?page={{ page_obj.paginator.num_pages }}"> ▷ </a>
            {% endif %}
    
        </div>
    ```