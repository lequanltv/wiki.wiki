jquery-ajax-form-submit

http://hayageek.com/jquery-ajax-form-submit/
***

jquery-ajax-load

	`$(".load_more").click(function (e) { //user clicks on button`
		`$(this).hide(); //hide load more button on click`
		`$('.animation_image').show(); //show loading image`
		`if(track_click <= total_pages) //make sure user clicks are still less than total pages`
		`{`
			`$.post('/site/load-more-course',{'page': track_click, 'q':key_search,'hl':language,'limit':limit}, function(data) {`
				`$(".load_more").show(); //bring back load more button`
				`$("#results").append(data); //append data received from server`
				`$("html, body").animate({scrollTop: $("#load_more_button").offset().top}, 500);`
				`$('.animation_image').hide(); //hide loading image once data is received`
				`track_click++; //user click increment on load button`
			`}).fail(function(xhr, ajaxOptions, thrownError) { `
				`alert(thrownError); //alert any HTTP error`
				`$(".load_more").show(); //bring back load more button`
				`$('.animation_image').hide(); //hide loading image once data is received`
			`});`
			
			`if(track_click >= total_pages)`
			`{`
				`$(".load_more").attr("disabled", "disabled");`
			`}`
		 `}`
		`});`

ajax-load-more

`<script>
var call_load = true;
var limit = 5;
var page = 2;
var course = "<?php echo $course['id']?>";
var pos = 0;
$(document).ready(function(){
    $(window).scroll(function(){
    	var topic_last = $( ".item-topic:last" );
    	var offset = topic_last.position();
    	if((offset.top - $(window).scrollTop()) < 800 && call_load && $(window).scrollTop() > pos){
        	pos = $(window).scrollTop();
    		call_load = false;
    		$.ajax(
    	    {
				url : '/site/load-more-topic',
				type: "GET",
				data : {'limit':limit,'page':page,'course':course},
				success: function(data, textStatus, jqXHR) 
				{
					$("#list-topic .panel-body").append('<div class="loading-topic">loading...</div>');
					setTimeout(function(){
						$("#list-topic .panel-body").append(data);
						page ++;
						call_load = true
						$('.loading-topic').hide();
					}, 500);
				},
				error: function(jqXHR, textStatus, errorThrown) 
				{
					console.log("error");
				}
			});		
        }
    });
});
</script>`