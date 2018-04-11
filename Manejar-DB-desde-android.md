Codi:

	PostService service = ServiceManager.getPostService();
        Call<Post> createCall = service.getPost("2");
        createCall.enqueue(new Callback<Post>() {
            @Override
            public void onResponse(Call<Post> call, Response<Post> response) {
                list_posts.add(response.body());
                listAdapter = new ListAdapter(list_posts);
                RecyclerView.LayoutManager mLayoutManager = new LinearLayoutManager(getApplicationContext());
                recyclerView.setLayoutManager(mLayoutManager);
                recyclerView.setItemAnimator(new DefaultItemAnimator());
                recyclerView.setAdapter(listAdapter);
            }

            @Override
            public void onFailure(Call<Post> call, Throwable t) {
            }
        });

Aixo agafa el post amb id 2.

Pasos:

	-Crear el servei que cridara la request  //PostService service = ServiceManager.getPostService();
	-Inicialitzar la crida Call<Post> createCall = service.getPost("2");
	-Encuar la crida, cal declarar l'objecte callback implementant les dos funcions onResponse i onFailure, que especifiquen el comportament en cas
	de que la request al servidor falli o respongui. Es la resta del codi.


	Aquest codi exmple agafa el post amb id = 2 de la BD i el posa com a llista de posts a la pantalla inicial de la app.


