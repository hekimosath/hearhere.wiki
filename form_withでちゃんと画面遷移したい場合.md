`<%= form_with(url: questions_create_path, local: true) do |f| %>`
こういう風に「local: true」を入れよう。

でも、controller側で

`  def create`
    `#質問作成POST受け取り`
    `Question.create(user_id: session[:user_id],title: params[:title],detail: params[:detail],status: Question::STATUS_ACCEPTING)`
    `redirect_to action: :complete`
  `end`
って感じで「redirect_to」入れてないと、勝手にAJAXになるから注意