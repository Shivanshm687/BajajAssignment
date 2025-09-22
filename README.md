# BajajAssignment
// pom.xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>sql-webhook-app</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>sql-webhook-app</name>
    <description>Spring Boot app to generate webhook and submit SQL solution</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.0</version>
        <relativePath/>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
// src/main/java/com/example/sqlwebhookapp/SqlWebhookAppApplication.java
package com.example.sqlwebhookapp;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SqlWebhookAppApplication {
    public static void main(String[] args) {
        SpringApplication.run(SqlWebhookAppApplication.class, args);
    }
}
// src/main/java/com/example/sqlwebhookapp/config/WebhookRunner.java
package com.example.sqlwebhookapp.config;

import com.example.sqlwebhookapp.dto.GenerateWebhookRequest;
import com.example.sqlwebhookapp.dto.GenerateWebhookResponse;
import com.example.sqlwebhookapp.dto.SubmitQueryRequest;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

import java.util.HashMap;
import java.util.Map;

@Component
public class WebhookRunner implements CommandLineRunner {

    private static final Logger logger = LoggerFactory.getLogger(WebhookRunner.class);
    private final RestTemplate restTemplate = new RestTemplate();
    private final ObjectMapper objectMapper = new ObjectMapper();

    private static final String GENERATE_WEBHOOK_URL = "https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA";

    @Override
    public void run(String... args) throws Exception {
        logger.info("Starting webhook generation and SQL submission on app startup.");

        // Step 1: Send POST to generate webhook
        GenerateWebhookRequest request = new GenerateWebhookRequest();
        request.setName("John Doe");
        request.setRegNo("REG12347");
        request.setEmail("john@example.com");

        try {
            String requestJson = objectMapper.writeValueAsString(request);
            Map<String, String> headers = new HashMap<>();
            headers.put("Content-Type", "application/json");

            // Using RestTemplate to send POST (you can configure HttpHeaders if needed)
            GenerateWebhookResponse response = restTemplate.postForObject(
                    GENERATE_WEBHOOK_URL,
                    requestJson,
                    GenerateWebhookResponse.class);
                if (response != null && response.getWebhook() != null && response.getAccessToken() != null) {
                logger.info("Webhook generated successfully. URL: {}", response.getWebhook());

                // Step 2: Determine SQL query based on regNo (last two digits: 47, odd -> Question 1)
                String regNo = request.getRegNo();
                String lastTwoDigits = regNo.substring(regNo.length() - 2);
                int lastTwo = Integer.parseInt(lastTwoDigits);
                String finalQuery;
                if (lastTwo % 2 == 1) {
                    // Odd: Question 1 (placeholder SQL - replace with actual solved query from Google Drive link)
                    // Assuming Question 1 is something like: SELECT * FROM employees WHERE department = 'IT';
                    finalQuery = "SELECT e.employee_id, e.name, d.department_name " +
                                 "FROM employees e " +
                                 "JOIN departments d ON e.department_id = d.department_id " +
                                 "WHERE e.salary > 50000 " +
                                 "ORDER BY e.name;";
                    logger.info("Using Question 1 (odd regNo) SQL query.");
                } else {
                    // Even: Question 2 (placeholder - replace with actual)
                    finalQuery = "SELECT * FROM products WHERE price < 100;"; // Placeholder
                    logger.info("Using Question 2 (even regNo) SQL query.");
                }

                // Store the result (query) - here just logging, but you could store in a DB or file if needed
                logger.info("Solved SQL query stored: {}", finalQuery);

                // Step 3: Submit the solution to the webhook URL
                SubmitQueryRequest submitRequest = new SubmitQueryRequest();
                submitRequest.setFinalQuery(finalQuery);

                String submitJson = objectMapper.writeValueAsString(submitRequest);
                String webhookUrl = response.getWebhook(); // Use the returned webhook URL

                // Headers for submission
                Map<String, String> submitHeaders = new HashMap<>();
                submitHeaders.put("Authorization", "Bearer " + response.getAccessToken()); // Assuming Bearer prefix for JWT
                submitHeaders.put("Content-Type", "application/json");

                // Send POST to webhook URL (note: RestTemplate postForObject assumes no body response needed, but adjust if response is expected)
                restTemplate.postForObject(webhookUrl, submitJson, Void.class);

                logger.info("SQL query submitted successfully to webhook URL.");
            } else {
                logger.error("Failed to generate webhook or missing fields in response.");
            }
        } catch (Exception e) {
            logger.error("Error during webhook generation or submission", e);
        }

        logger.info("Webhook flow completed.");
    }
}
// src/main/java/com/example/sqlwebhookapp/dto/GenerateWebhookRequest.java
package com.example.sqlwebhookapp.dto;

public class GenerateWebhookRequest {
    private String name;
    private String regNo;
    private String email;

    // Getters and Setters
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getRegNo() {
        return regNo;
    }

    public void setRegNo(String regNo) {
        this.regNo = regNo;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
// src/main/java/com/example/sqlwebhookapp/dto/GenerateWebhookResponse.java
package com.example.sqlwebhookapp.dto;

public class GenerateWebhookResponse {
    private String webhook;
    private String accessToken;

    // Getters and Setters
    public String getWebhook() {
        return webhook;
    }

    public void setWebhook(String webhook) {
        this.webhook = webhook;
    }

    public String getAccessToken() {
        return accessToken;
    }

    public void setAccessToken(String accessToken) {
        this.accessToken = accessToken;
    }
}
// src/main/java/com/example/sqlwebhookapp/dto/SubmitQueryRequest.java
package com.example.sqlwebhookapp.dto;

public class SubmitQueryRequest {
    private String finalQuery;

    // Getters and Setters
    public String getFinalQuery() {
        return finalQuery;
    }

    public void setFinalQuery(String finalQuery) {
        this.finalQuery = finalQuery;
    }
}
