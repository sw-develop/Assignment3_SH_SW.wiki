

## ETC
- FastAPI 공식문서 참고해서 폴더 구조 분리하기
- 리팩토링할 부분 : app.py에서 내가 작성한 POST 코드 상세하게 분리하기(app.py에서의 코드 줄이기)

## ERD 고민 참고 
https://github.com/Pre-Onboarding-Listerine/wanted-lab-assignment/wiki/20211108-ERD-회의

## 검색, 추가 개선 참고
개선 참고1) Company Search
```python
class CompanyList(Resource):
    def get(self):
        country_code = request.headers.get("x-wanted-language", "ko")
        company_name = request.args.get("query")

        country = Country.query.filter_by(name=country_code).first()

        if country is None:
            return {"message": "COUNTRY_NOT_SUPPORTED"}, 404

        selected_companies = (
            db.session.query(company_countries).filter_by(country_id=country.id).all()
        )

        result = [
            {"company_name": company.translated_name}
            for company in selected_companies
            if company_name in company.translated_name
        ]

        if len(result) == 0:
            return {"message": "COMPANY NOT FOUND"}, 404

        return result, 200
```

개선 참고2) Company Creation
```python
class CompanyView(View):
    def post(self, request):
        user_lang = request.headers.get('x-wanted-language', 'ko')
        data = json.loads(request.body)

        company_names = data.get('company_name')
        tags = data.get('tags')

        company = Company.objects.create()

        for co_lang, co_name in company_names.items():
            CompanyName.objects.create(name=co_name, lang=co_lang, company=company)

        for tag in tags:
            for tag_lang, tag_name in tag['tag_name'].items():
                new_tag = Tag.objects.create(lang=tag_lang, name=tag_name)
                CompanyTag.objects.create(company_id=company.id, tag_id=new_tag.id)

        ret_data = {
            'company_name': company_names[user_lang],
            'tags': [tag['tag_name'][user_lang] for tag in tags]
        }

        return JsonResponse(data=ret_data, status=201)
```

## DB hit 줄이기 참고
관련 참고 글) https://blog.myungseokang.dev/posts/django-query-optimization/

[https://github.com/JE6BOKM/wanted/blob/develop/apps/company_info/views.py#L106](https://github.com/JE6BOKM/wanted/blob/develop/apps/company_info/views.py#L106)

관련 내용으로는 참고 바랍니다.

[prefetch_related](https://docs.djangoproject.com/en/3.2/ref/models/querysets/#prefetch-related)

[select_related](https://docs.djangoproject.com/en/3.2/ref/models/querysets/#select-related)

django 개발자고 몰랐던 내용이라면 도움이 될거같습니다

**[views.py](https://github.com/JE6BOKM/wanted/blob/develop/apps/company_info/views.py)**

[JE6BOKM/wanted](https://github.com/JE6BOKM/wanted)

| 봇이 추가한

[GitHub](https://w1635403572-36t214024.slack.com/services/B02KRBTP142)