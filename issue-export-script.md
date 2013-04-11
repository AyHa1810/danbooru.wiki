    #!/usr/bin/env ruby

    require 'octokit'
    require 'date'

    USERNAME="r888888888"
    PASSWORD=File.read(File.expand_path("~/.git/github-password"))
    USER="r888888888"
    PROJECT="danbooru"
    client = Octokit::Client.new(:login => USERNAME, :password => PASSWORD)
    issues = []
    temp_issues = []
    page = 0

    begin
    	page = page +1
    	temp_issues = client.list_issues("#{USER}/#{PROJECT}", :state => "open", :page => page)
    	issues = issues + temp_issues;
    end while not temp_issues.empty?

    issues.each do |issue|
      puts "Issue #{issue['number']}"

      puts "Title: " + issue['title']
      puts issue['body']
      puts "-" * 40
    end
