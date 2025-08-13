海角封神邻居莹姐的背景故事

// 追加输入框
var num = 3;  // 初始化form id 从2开始
layui.use(['form'], function(){
  var form = layui.form
  ,layer = layui.layer;
  
  $('.add').click(function(){
   
    var drug_name = $('input[name="drug_name"]').val();
    if (drug_name == '') {
      layer.msg('搜索内容不能为空', function(){ });
      return false
    }
    var html = "<form class='layui-form' id='form" + num + "'>\
                  <div class='xhzy' style='width:95%;height:0.7rem; margin:0.4rem auto;text-align:center;'>\
                    <div style='width:88%;height:.75rem; float:left;border-radius:6px 0 0 6px;border:1px solid #ababab;box-sizing:border-box; background:#fff'>  \
                      <div class='yysb_ks' onclick='yysb("+num+")' data-num='"+num+"' style='width:10%;height:.75rem;float:left;'><i class='fa fa-microphone' style='font-size:0.36rem;line-height:0.75rem;color:#888;'></i></div>\
                      <input data-input_num='"+num+"'  class='input-text input_text_"+num+"' id='drugname' name='drug_name' style='width:89%;height:100%;box-sizing:border-box;border:none;border-radius:6px;font-size:0.28rem'  placeholder='输入相互作用药品/成分名称'>\
                    </div>\
                    <div style='width:12%;height:.75rem;border:1px solid #3385ff;float:left;line-height:.75rem;border-radius:0px 6px 6px 0px;background:#3385ff;color:#fff;font-size:0.32rem; box-sizing: border-box;' onclick='delForm("+num+")'>\
                      <i class='fa fa-minus' aria-hidden='true' style='font-size:0.36rem;color:#fff'></i>\
                    </div>   \
                  </div>\
                </form>"
   
    // 检测动态表单是否为空
    if (checkform() == false) {
      
       console.log("form id："+ num)
 
      $(".addform").append(html);   //追加html
      num += 1;
      form.render();  //重新刷新表单
    }
    
  })
 
  //////////////文字补全//////////////
$(function() {
  
  document.addEventListener('input', function(e) {
    if (e.target.classList.contains('input-text')) {
      const inputNum = e.target.getAttribute('data-input_num');
      $('.input_text_'+inputNum).autocomplete({
        source:function(request,response){
 
          console.log(`Input Number: ${inputNum}, Value: ${e.target.value}`);
          
          var name = e.target.value
          $.ajax({
            type:"POST",
            url:"/custom/xhzy/lx",
            dataType : "json",
            cache : false,
            async : false,
            data : 'name='+name,
            success : function(json) {
              var json_data = json['data'];
              var eval_data = eval (json_data);//json数组
              response($.map(eval_data,function(item){  
                return {
                  label:item,//下拉框显示值 label:item.drugwhole
                  value:item,//选中后，填充到input框的值
                  //id:item.id//选中后，填充到id里面的值
                }
              }));
            }
          });
        },
      })
    }
  });
})
