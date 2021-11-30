ERD 고민 참고) https://github.com/Pre-Onboarding-Listerine/wanted-lab-assignment/wiki/20211108-ERD-회의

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