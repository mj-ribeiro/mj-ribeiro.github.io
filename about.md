---
layout: default
title: About
---

<style>
.about-container {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 40px;
    margin-top: 30px;
    flex-wrap: wrap;
}

.about-text {
    flex: 1 1 600px;
    min-width: 280px;
}

.about-text h1 {
    margin-top: 0;
    margin-bottom: 20px;
    font-size: 2rem;
}

.about-text p {
    text-align: justify;
    line-height: 1.7;
    font-size: 1.05rem;
    margin-bottom: 18px;
}

.about-links {
    margin-top: 20px;
}

.about-links a {
    display: inline-block;
    margin-right: 15px;
    margin-bottom: 10px;
    padding: 10px 18px;
    text-decoration: none;
    border: 1px solid #333;
    border-radius: 6px;
    color: #333;
    font-weight: 500;
    transition: all 0.2s ease;
}

.about-links a:hover {
    background-color: #333;
    color: #fff;
}

.about-image {
    flex: 0 0 320px;
    max-width: 320px;
}

.about-image img {
    width: 100%;
    height: auto;
    border-radius: 10px;
    display: block;
    object-fit: cover;
    box-shadow: 0 4px 14px rgba(0,0,0,0.12);
}

@media (max-width: 768px) {
    .about-container {
        flex-direction: column;
    }

    .about-image {
        max-width: 100%;
    }
}
</style>

<div class="about-container">
    
    <div class="about-text">
        <h1>Welcome to my website!</h1>

        <p>
            Marcos Ribeiro holds a Ph.D. in Applied Economics from the 
            University of São Paulo (FEARP-USP), Brazil, where he is currently 
            a postdoctoral researcher. His research lies at the intersection 
            of macroeconomics, technological change, and labor economics, 
            with a particular emphasis on the economic implications of 
            automation, artificial intelligence, and structural transformation.
        </p>

        <p>
            His work combines quantitative economic modeling, computational 
            methods, and econometric analysis to investigate how technological 
            advances reshape labor markets, income distribution, and 
            economic development.
        </p>

        <p>
            He has international research experience at the University of 
            Barcelona and previously spent three years in the private sector 
            as a data scientist in the agribusiness industry.
        </p>

        <p>
            His research has been published in international peer-reviewed 
            journals, including the <em>Journal of Macroeconomics</em>, <em>
            World Development</em> and <em>Economic Modelling</em>.
        </p>
        <div class="about-links">
            <a href="https://busca-cv-lattes.cnpq.br/curriculo/8231600262261719" target="_blank">Lattes</a>
            <a href="https://mj-ribeiro.github.io/cv.pdf" target="_blank">CV</a>
        </div>
    </div>

    <div class="about-image">
        <img src="/assets/img/me.jpeg" alt="Photo of Marcos Júnio Ribeiro">
    </div>

</div>